# Santélia — Supervision : SIEM et détection d'intrusion

> Brique 03 — Wazuh en conteneurs. Déploiement, attaque provoquée et alerte observée.
> 04/12/2026

---

## 1. Objet

Mettre en place une détection d'intrusion sur le parc Santélia : transformer un comportement suspect en alerte horodatée, rattachée à une technique d'attaque connue.

Complète la supervision par métriques de la même brique. L'une demande si le service répond encore, l'autre si quelqu'un essaie d'entrer.

---

## 2. Architecture du montage

<figure>
  <img src="figures/fig-16-wazuh-architecture.svg" alt="Architecture du montage Wazuh">
  <figcaption>Le gestionnaire reçoit, le nœud transmet, la station d'audit attaque. Trois machines, un seul segment réseau.</figcaption>
</figure>

| Rôle | Machine | Adresse | Nature |
| --- | --- | --- | --- |
| Gestionnaire | `srv-debian` | 192.168.1.125 | Machine physique, hors du cluster |
| Agent 001 | `pve-a` | 192.168.1.151 | Nœud principal, Debian 12 |
| Source d'attaque | `kali-audit` | 192.168.1.245 | Station d'audit |

**Le gestionnaire est hors de l'infrastructure supervisée.** Un détecteur installé sur la machine qu'il surveille ne signale pas la panne de cette machine.

**Le nœud supervisé est celui de l'audit.** `pve-a` est déjà la cible du scan de vulnérabilités, et porte la limitation de tentatives posée lors de la remédiation. Les deux travaux se répondent.

---

## 3. Installation du serveur, en conteneurs

### Pourquoi des conteneurs

L'installation est **dockerisée** pour deux raisons : la pratique et la performance.

| Raison | Ce qu'elle apporte |
| --- | --- |
| **Pratique** | Un seul fichier décrit la pile entière ; le déploiement se rejoue à l'identique, sur n'importe quelle machine de destination |
| **Performance** | Chaque composant dispose de sa propre enveloppe mémoire, sans que l'un puisse affamer les autres |
| **Isolation** | Les trois services communiquent par un réseau interne dédié ; les ports publiés sont limités à ceux qui doivent l'être, et chacun est justifié |
| **Réversibilité** | L'ensemble se retire d'une commande, sans laisser de paquets sur le système |

**L'assistant officiel reste possible.** Il installe les trois composants directement sur le système. Il est plus rapide à mettre en œuvre, mais il lie la plateforme à la machine et rend la désinstallation plus lourde.

**Ce que la conteneurisation ne dispense pas de faire.** Les trois composants doivent partager une chaîne de certificats générée avant le premier démarrage. C'est l'étape propre à cette pile, quelle que soit la méthode d'installation.

### La chaîne de déploiement

Le déploiement ne se fait **pas** avec un fichier de composition écrit à la main. Les trois composants doivent partager une chaîne de certificats générée par un outil dédié, sans quoi ils refusent de se parler.

| Étape | Opération | Point déterminant |
| --- | --- | --- |
| 1 | Récupération du dépôt officiel, branche 4.14 | Le dépôt fournit la composition et l'outil de certificats |
| 2 | Placement dans le répertoire des applications | Arborescence cohérente avec les autres piles |
| 3 | **Génération des certificats** | Étape obligatoire avant tout démarrage |
| 4 | Publication du port du tableau de bord | Le port usuel est déjà occupé, un port alternatif est retenu |
| 5 | **Restriction du moteur d'indexation** | Le port publié par défaut est ramené à l'adresse de bouclage |
| 6 | Démarrage de la pile | Trois conteneurs, une base et deux services |

```
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.0
cd wazuh-docker/single-node

docker compose -f generate-indexer-certs.yml run --rm generator

sed -i 's|      - 443:5601|      - 8444:5601|' docker-compose.yml

sed -i -E 's|^(\s*- )"?9200:9200"?$|\1127.0.0.1:9200:9200|' docker-compose.yml
grep -n 9200 docker-compose.yml

docker compose up -d
docker compose ps
```

**La seconde substitution n'est pas cosmétique.** Le moteur d'indexation est publié sur toutes les interfaces par la composition officielle. Il est ramené à la boucle locale avant le premier démarrage, pour que la restriction soit un choix de déploiement et non une correction après coup. Le conteneur est recréé au redémarrage suivant ; la donnée reste dans son volume.

### La génération des certificats

L'outil produit onze fichiers : une autorité racine, puis une paire pour l'administrateur, une pour le moteur d'indexation, une pour le gestionnaire et une pour le tableau de bord.

| Observation | Interprétation |
| --- | --- |
| Le dossier devient illisible sans élévation | Les permissions sont volontairement restreintes aux comptes internes des conteneurs |
| Les propriétaires affichés semblent incohérents | Ce sont des identifiants numériques résolus en noms locaux qui n'ont pas de rapport |
| Les fichiers font entre 1 et 2 kilo-octets | Clés privées et certificats publics |

**Ces certificats ne sont pas décoratifs.** Ils chiffrent les échanges entre les trois conteneurs. Sans eux, le gestionnaire refuse de démarrer et le tableau de bord affiche une erreur de connexion.

### Les trois composants

| Composant | Image | Rôle | Empreinte mémoire |
| --- | --- | --- | --- |
| Moteur d'indexation | `wazuh/wazuh-indexer` | Stocke et recherche les événements | Tas Java de **1 Gio** |
| Gestionnaire | `wazuh/wazuh-manager` | Reçoit les journaux, applique les règles | ~500 Mio |
| Tableau de bord | `wazuh/wazuh-dashboard` | Interface d'analyse | ~300 Mio |

### Les ports publiés

Le port usuel du tableau de bord était déjà occupé sur la machine d'accueil. La pile a donc été publiée sur un **port alternatif**, choisi libre avant le déploiement.

| Port | Usage | Publication |
| --- | --- | --- |
| **8444** | Tableau de bord | Toutes interfaces, accès authentifié |
| 1514 | Réception des journaux des agents | Toutes interfaces, nécessaire |
| 1515 | Enrôlement des agents | Toutes interfaces, à filtrer |
| 514 | Réception syslog | Toutes interfaces, nécessaire |
| 55000 | Interface de programmation | Toutes interfaces, accès par jeton |
| **9200** | **Moteur d'indexation** | **Boucle locale uniquement** |

**Un port publié par défaut n'est pas un port nécessaire.** La composition officielle publie le moteur d'indexation sur toutes les interfaces. Ce moteur est une base de recherche sans authentification par défaut côté port : joignable depuis le réseau, il expose l'index complet des journaux, donc l'inventaire du parc et les traces d'activité. La restriction se lit sur `docker ps`, jamais dans la documentation du fournisseur.

**Vérifier les ports avant de déployer** fait partie de la préparation, au même titre que la mémoire ou le disque.

### L'accès au tableau de bord

```
https://192.168.1.125:8444
```

Certificat auto-signé, l'avertissement du navigateur est normal. Compte `admin`.

---

## 4. Installation de l'agent

| Étape | Opération | Point déterminant |
| --- | --- | --- |
| 1 | Génération de la commande dans le tableau de bord | Paquet DEB, adresse du gestionnaire, nom d'agent |
| 2 | Prérequis sur le nœud | `lsb-release`, absent par défaut sur Debian |
| 3 | Neutralisation de `sudo` | Le compte root de Proxmox n'a pas `sudo` installé |
| 4 | Installation du paquet | Les deux variables d'adresse et de nom sont portées par la commande |
| 5 | Démarrage et activation | Sans activation, l'agent ne revient pas après redémarrage |

<figure>
  <img src="figures/fig-17-wazuh-deploiement-agent.png" alt="Commande d'installation de l'agent générée par le tableau de bord">
  <figcaption>La commande d'installation de l'agent, générée par le tableau de bord.</figcaption>
</figure>

### Le résultat

<figure>
  <img src="figures/fig-22-wazuh-agent.png" alt="Agent 001 actif dans le tableau de bord">
  <figcaption>Agent actif, contact continu, inventaire système remonté.</figcaption>
</figure>

| Élément | Valeur |
| --- | --- |
| Identifiant | 001 |
| Nom | `pve-a` |
| Adresse de la machine | 192.168.1.151 |
| **Adresse enregistrée côté gestionnaire** | **`any` — aucune restriction d'origine** |
| Version d'agent | 4.14.0 |
| Système | Debian GNU/Linux 12 |
| Enregistrement | 3 décembre 2026 à 09:59:17 |
| Dernier contact | 3 décembre 2026 à 10:40:17 |

**L'inventaire remonte seul** : deux cœurs, 5,8 Gio, processeur détecté, nom d'hôte. C'est une conséquence directe de l'agent, pas une saisie.

**L'adresse enregistrée est `any`, et ce n'est pas un détail.** Le gestionnaire accepte l'agent depuis n'importe quelle adresse du réseau, sans contrôle préalable d'origine. C'est la preuve directe du point de vigilance n° 1 : l'enrôlement est ouvert. La valeur affichée se contrôle avec `agent_control -l` sur le gestionnaire, pas dans l'interface.

### Reprise après arrêt de la pile

La pile a été arrêtée, puis redémarrée sans aucune réinstallation. Les trois conteneurs remontent et l'agent repasse **Active** de lui-même : le gestionnaire retrouve son agent enregistré, l'agent retrouve son gestionnaire. Aucun réenrôlement, aucune perte d'inventaire.

Les premières secondes affichent un message d'attente sur la base interne des agents, le temps que le gestionnaire initialise son fichier. Ce message disparaît seul.

**Ce que cette manipulation démontre.** Une plateforme de détection qui ne survit pas à son propre redémarrage ne détecte pas les incidents qui suivent un redémarrage. La séquence arrêt puis reprise est donc un test d'exploitation à part entière, pas une manipulation de confort. Elle se planifie avant une mise à jour, jamais pendant.

---

## 5. L'attaque provoquée

Depuis la station d'audit, connexions répétées sur le compte `root` du nœud avec des mots de passe erronés.

<figure>
  <img src="figures/fig-21-kali-tentatives.png" alt="Tentatives d'authentification depuis la station d'audit">
  <figcaption>Trois refus, puis coupure immédiate de la session.</figcaption>
</figure>

**La coupure vient d'une mesure déjà en place.** La limitation du nombre de tentatives par session a été posée lors de l'audit de sécurité. Elle produit ici son second effet : au-delà du ralentissement, elle **génère un signal** que le détecteur relève et classe.

---

## 6. Les alertes observées

### Avant l'attaque

<figure>
  <img src="figures/fig-18-wazuh-avant.png" alt="Compteurs avant l'attaque">
  <figcaption>Référence : 209 alertes, toutes de conformité, et zéro échec d'authentification.</figcaption>
</figure>

| Compteur | Valeur |
| --- | --- |
| Total | **209** |
| Niveau 12 et plus | 0 |
| **Échec d'authentification** | **0** |
| Authentification réussie | 0 |

**Les 209 alertes ne sont pas suspectes.** Elles proviennent du contrôle de conformité au référentiel de durcissement Debian, exécuté à la mise en service : chaque écart à une règle produit une alerte. Le dire évite une lecture alarmiste du chiffre.

### Après l'attaque

<figure>
  <img src="figures/fig-19-wazuh-apres.png" alt="Compteurs après l'attaque">
  <figcaption>Cinq groupes de règles supplémentaires, dont trois liés à l'authentification.</figcaption>
</figure>

| Compteur | Avant | Après |
| --- | --- | --- |
| Total | 209 | **230** |
| Niveau 12 et plus | 0 | **0** |
| **Échec d'authentification** | 0 | **21** |
| Authentification réussie | 0 | 0 |

L'évolution des groupes de règles est plus parlante que le total : `sshd`, `authentication_failed`, `syslog`, `access_control` et `pam` apparaissent, alors qu'ils étaient absents.

### Les techniques d'attaque reconnues

<figure>
  <img src="figures/fig-23-wazuh-mitre.png" alt="Tactiques MITRE ATT&amp;CK rattachées">
  <figcaption>Le référentiel rattache les essais à deux tactiques : accès aux identifiants et déplacement latéral.</figcaption>
</figure>

| Tactique | Occurrences | Ce qu'elle désigne |
| --- | --- | --- |
| **Credential Access** | **18** | Tentatives d'obtention d'identifiants valides |
| **Lateral Movement** | **9** | Déplacement d'une machine vers une autre avec un compte obtenu |

**La seconde tactique est la plus instructive.** Le détecteur ne se contente pas de compter des échecs : il identifie le **but** de la séquence, atteindre une autre machine. C'est ce qui distingue une alerte de sécurité d'un simple compteur d'erreurs.

### Le détail des règles

<figure>
  <img src="figures/fig-20-wazuh-evenements.png" alt="Événements horodatés avec règle et niveau">
  <figcaption>Chaque alerte porte son horodatage, son agent, sa règle et son niveau.</figcaption>
</figure>

| Description | Niveau | Identifiant |
| --- | --- | --- |
| `sshd: authentication failed` | 5 | 5760 |
| `PAM: User login failed` | 5 | 5503 |
| **`Maximum authentication attempts exceeded`** | **8** | **5758** |
| `syslog: User authentication failure` | 5 | 2501 |
| **`syslog: User missed the password more than one time`** | **10** | **2502** |

**Le niveau le plus élevé observé est 10**, porté par la règle de regroupement. Le niveau 8 correspond exactement à la limitation de tentatives : la mesure de durcissement produit une alerte distincte, plus grave qu'un simple échec.

**Aucune alerte de niveau 12 ou plus.** C'est attendu : ce niveau demande une fréquence et un regroupement que quelques séries manuelles n'atteignent pas.

---

## 7. Analyse

### 7.1 L'écart entre les tentatives et les alertes

Une douzaine de mots de passe tapés, **21 échecs comptés**.

| Cause | Mécanisme |
| --- | --- |
| Essais de clés | Le client tente l'authentification par clé avant le mot de passe ; chaque clé refusée est un échec |
| Événement de coupure | La fermeture de session pour dépassement produit sa propre alerte |
| Délai de collecte | L'agent transmet par lots ; un compteur peut évoluer après le relevé |

**Ce n'est pas un défaut de mesure.** Un événement de sécurité produit plusieurs traces selon les couches qui l'observent : le service, la bibliothèque d'authentification, puis le système. Le détecteur les agrège au lieu d'en choisir une.

### 7.2 Techniques d'attaque rattachées

Le référentiel public des techniques d'attaquants classe ces essais en deux entrées voisines :

**Force brute** : essai systématique de nombreuses combinaisons d'identifiants jusqu'à en trouver une valide, sans connaissance préalable du compte.

**Devinette de mot de passe** : variante ciblée, sur un compte déjà connu de l'attaquant. C'est le cas ici, le compte `root` étant recherché.

La distinction n'est pas cosmétique : la première vise un service, la seconde vise une personne ou un rôle.

### 7.3 Réaction proposée pour Santélia

Dans l'ordre de priorité, et pour une machine qui doit héberger des dossiers patients :

| Priorité | Mesure | Effet réel | État |
| --- | --- | --- | --- |
| **1** | **Authentification par clé seulement** | Supprime l'authentification par mot de passe, donc la surface visée | Partiel sur le cluster, à généraliser |
| **2** | **Limiter les tentatives** | Ralentit et **produit une alerte de niveau 8** | En place depuis l'audit |
| **2** | **Alerter un humain** | Transforme la détection en action | À organiser |
| **3** | Filtrer l'accès au port | Réduit l'exposition à un segment | À planifier |
| **4** | Bloquer l'adresse source | L'attaquant change d'adresse | Urgence seulement |

**Pourquoi bloquer l'adresse arrive en dernier.** Une adresse se change en quelques secondes. Le filtrage par segment coûte plus cher à contourner, mais reste un correctif de périmètre. La seule mesure qui supprime la surface d'attaque visée est la suppression du mot de passe comme moyen d'authentification.

**Ce que la détection ne fait pas.** Elle prévient, elle ne bloque pas. Sans personne pour lire l'alerte, la détection ne produit qu'un journal.

---

## 8. Points de vigilance

| # | Point | Mesure appliquée |
| --- | --- | --- |
| 1 | Port d'écoute des agents ouvert sur tout le réseau, agent accepté depuis `any` | L'enrôlement n'est pas authentifié, à filtrer |
| **2** | **Moteur d'indexation publié sur toutes les interfaces par la composition officielle** | **Publication ramenée à la boucle locale avant le premier démarrage** |
| 3 | Port du tableau de bord déplacé | Port usuel occupé, publication sur un port alternatif vérifié libre |
| 4 | Certificats illisibles sans élévation | Permissions restreintes aux comptes internes, comportement attendu |
| 5 | Aucune alerte de niveau 12 atteinte | Comportement attendu sur des essais manuels |
| 6 | Système annoncé en Debian 13, réellement en Debian 12 | Écart de référence sans incidence sur le fonctionnement |

**N° 1** mérite d'être compris : un agent peut s'enrôler depuis n'importe quelle machine du réseau, sans contrôle préalable. Un attaquant pourrait injecter de faux journaux pour masquer son activité. Le relevé `agent_control -l`, qui affiche `any` comme adresse, en est la démonstration directe.

**N° 2** n'est pas une maladresse de configuration : c'est le comportement par défaut de la composition officielle. Un port publié par défaut devient une exposition dès que la pile quitte le poste de test. Le contrôle se fait sur `docker ps`, pas dans la documentation du fournisseur.

**N° 4** explique un comportement qui surprend au premier déploiement. Le dossier des certificats devient inaccessible à l'utilisateur courant. C'est le signe que la protection fonctionne, pas d'une erreur.

---

## 9. Ce que cette brique apporte au dossier

| Apport | Détail |
| --- | --- |
| Une détection qui voit l'actif | L'audit relevait une exposition statique ; la détection relève une tentative, avec l'heure, la source et la technique |
| Une mesure de conformité | Le contrôle de durcissement relève 111 règles non satisfaites sur 207 |
| Des failles logicielles réelles | Le scan de vulnérabilités trouve 3 failles critiques et 20 élevées sur les paquets du nœud |
| Une justification de l'automatisation | Un durcissement appliqué à la main ne tient pas au prochain déploiement |

**La conformité mesurée.** Le rapport de durcissement donne 74 règles satisfaites, 111 non satisfaites, et un score de 40 %. Autrement dit, la machine n'applique pas la moitié des recommandations du référentiel. Ce n'est pas une faute, c'est une mesure : elle fixe un point de départ pour la brique d'automatisation.

---

## Annexe A — Relevés bruts

### A.1 Contexte du déploiement

```
Dépôt        : wazuh/wazuh-docker, branche v4.14.0
Gestionnaire : wazuh/wazuh-manager 4.14.0
Indexeur     : wazuh/wazuh-indexer 4.14.0
Interface    : wazuh/wazuh-dashboard 4.14.0
Tas Java     : -Xms1g -Xmx1g
Hôte         : srv-debian, 192.168.1.125
Port interface : 8444 (443, 8443 et 9443 occupés)
Ports agents   : 1514, 1515, 514
Port API       : 55000
Port indexeur  : 9200, boucle locale uniquement
Certificats    : 11 fichiers générés avant le premier démarrage
```

### A.2 Agent enregistré

```
ID 001 · pve-a · 192.168.1.151 · Wazuh v4.14.0
IP enregistrée côté gestionnaire : any (aucune restriction d'origine)
Debian GNU/Linux 12 · cluster node : node01
Enregistrement  : Dec 3, 2026 @ 09:59:17
Dernier contact : Dec 3, 2026 @ 10:40:17
Inventaire      : 2 cœurs · 5.8GB · Intel Core i5-8500 @ 3.00GHz
```

### A.3 Avant l'attaque

```
Total                    209
Level 12 or above alerts   0
Authentication failure     0
Authentication success     0
Groupes de règles : sca, osssec
```

### A.4 Après l'attaque

```
Total                    230
Level 12 or above alerts   0
Authentication failure    21
Authentication success     0
Groupes de règles : sca, authentication_failed, syslog,
                    sshd, access_control, pam, ossec
```

### A.5 Techniques rattachées

```
Top Tactics
Credential Access   18
Lateral Movement     9
```

### A.6 Règles déclenchées

```
Dec 3, 2026 @ 10:19:04.349  pve-a  syslog: User missed the password more than one time   level 10  rule 2502
Dec 3, 2026 @ 10:19:04.348  pve-a  syslog: User authentication failure                   level  5  rule 2501
Dec 3, 2026 @ 10:19:04.347  pve-a  Maximum authentication attempts exceeded             level  8  rule 5758
Dec 3, 2026 @ 10:19:02.347  pve-a  sshd: authentication failed.                         level  5  rule 5760
Dec 3, 2026 @ 10:18:58.347  pve-a  sshd: authentication failed.                         level  5  rule 5760
Dec 3, 2026 @ 10:18:56.391  pve-a  sshd: authentication failed.                         level  5  rule 5760
Dec 3, 2026 @ 10:18:56.347  pve-a  PAM: User login failed.                              level  5  rule 5503
```

### A.7 Contrôle de conformité et de vulnérabilités

```
Référentiel : Center for Internet Security Debian Linux 12 Benchmark v1.1.0
Réussies    : 74
Échouées    : 111
Sans objet  : 22
Score       : 40 %

Vulnérabilités détectées : 3 critiques · 20 élevées · 44 moyennes · 8 faibles
Paquets les plus exposés : libxml2 (14) · gnutls-bin (4) · libgnutls-dane0 (4)
                           libgnutls30 (4) · libgnutlsxx30 (4)
```

### A.8 Reprise après arrêt de la pile

Arrêt puis démarrage des trois conteneurs, sans réinstallation :

```
Container single-node-wazuh.indexer-1  Started
Container single-node-wazuh.manager-1  Started
Container single-node-wazuh.dashboard-1 Started
```

Contrôle des agents sur le gestionnaire :

```
2026/12/04 14:28:06 agent_control: INFO: Cannot find 'queue/db/wdb'.
                    Waiting 1 seconds to reconnect.

Wazuh agent_control. List of available agents:
  ID: 000, Name: wazuh.manager (server), IP: 127.0.0.1, Active/Local
  ID: 001, Name: pve-a, IP: any, Active
```

**Lecture :** l'agent 001 repasse `Active` sans réenrôlement, et son adresse enregistrée reste `any`. Le message d'attente porte sur la base interne des agents, initialisée au démarrage du gestionnaire : il disparaît seul en quelques secondes.

---

*Documentation technique — brique 03, détection d'intrusion.*
