# Santélia — Wazuh : détecter, contrôler, réagir

> Brique 03 — les trois thèmes du TP, du fonctionnement à la mesure.
> 10 décembre 2026

---

## 1. Objet

Ce document couvre les trois thèmes de l'exploration Wazuh : **détecter** une attaque et la qualifier, **contrôler** l'état réel d'une machine, **réagir** sans attendre un humain. Une dernière partie couvre les six modules complémentaires.

Chaque thème se termine par ce qu'il démontre, et par ce qu'il ne démontre pas.

---

## 2. L'architecture

| Composant | Rôle | Où |
| --- | --- | --- |
| **Agent** | collecte les journaux, surveille les fichiers, exécute les ordres de réaction | machine surveillée |
| **Serveur** | décode, applique les règles, produit les alertes, pilote la réaction | machine de supervision |
| **Indexeur** | stocke les alertes | même machine |
| **Tableau de bord** | l'interface de lecture | même machine, port 8444 |

| Port | Usage | Sens |
| --- | --- | --- |
| 1514 | événements | agent → serveur |
| 1515 | enrôlement, une seule fois | agent → serveur |
| 55000 | interface de programmation | outil → serveur |
| **9200** | indexeur | **boucle locale uniquement** |
| 8444 | tableau de bord | navigateur → interface |

**L'indexeur n'écoute qu'en `127.0.0.1`** : la base des journaux n'est pas joignable depuis le réseau. C'est un choix de déploiement, pas le comportement par défaut.

---

## 3. Le trajet d'un événement

Un programme écrit une ligne → l'agent la transmet → le décodeur la découpe en champs → les règles attribuent un niveau de 0 à 15 → une alerte est créée → elle est stockée → elle s'affiche.

Une connexion SSH suffit à le vérifier aux deux bouts :

<figure>
  <img src="figures/fig-36-wazuh-trajet-evenement.png" alt="Trois alertes produites par une seule connexion SSH">
  <figcaption>Une connexion SSH, trois alertes en treize millisecondes : le service, puis la session ouverte, puis la session fermée.</figcaption>
</figure>

**Si une alerte n'apparaît pas**, chercher où le trajet s'arrête : l'événement n'est pas écrit, l'agent ne l'envoie pas, le décodeur ne le comprend pas, ou aucune règle ne correspond.

---

## 4. Les niveaux

Niveau 0 ignoré · 2 à 4 information · 5 à 7 échec isolé · 8 à 11 événement important · 12 à 15 grave, attaque probable ou réussie.

Niveaux observés sur ce lab :

| Règle | Niveau | Ce que c'est |
| --- | --- | --- |
| 5501, 5502, 5715 | 3 | session ouverte, connexion réussie |
| 554 | 5 | fichier ajouté |
| **550, 553** | **7** | fichier modifié ou supprimé |
| 5758 | 8 | nombre de tentatives dépassé |
| **5763, 2502** | **10** | force brute corrélée |

**Aucune alerte de niveau 12 à 15** : ce niveau demande une attaque probable ou réussie, soit une fréquence que dix mots de passe n'atteignent pas.

---

## 5. Les champs d'une alerte

`rule.id` et `rule.level` disent quelle règle et quelle gravité. `agent.name` dit quelle machine. `data.srcip` et `data.dstuser` disent d'où et sur quel compte. `syscheck.diff` donne le contenu avant et après. `rule.mitre` porte la technique, `rule.gdpr` l'article concerné.

**Piège de filtrage.** Une alerte de surveillance de fichiers n'a ni adresse source ni compte visé : le changement vient de la machine elle-même. Filtrer du FIM sur `data.srcip` ne renvoie rien, et ce n'est pas une absence d'activité.

---
---

# Thème 1 · Détecter

## 6. L'analyse des journaux

L'agent lit des fichiers de `/var/log`, le journal système, ou le journal d'événements Windows. Plus de trois mille règles sont fournies : SSH, sudo, Apache, pare-feu, Windows. Ça se règle par les blocs `<localfile>` de l'agent.

**Pour Santélia** : voir qui se connecte aux serveurs et repérer les échecs répétés. C'est ce que la force brute du 3 décembre a produit : **21 échecs d'authentification**, 230 alertes au total contre 209 avant.

## 7. Les règles personnalisées

| Sorte | Ce qu'elle fait |
| --- | --- |
| **Simple** | reconnaît un type de ligne, sans hériter : 5710, un compte inexistant en SSH |
| **Enfant** | hérite par `<if_sid>` et ajoute une condition |
| **Corrélation** | compte des occurrences dans une fenêtre de temps |

```xml
<rule id="100100" level="10">
  <if_sid>5710</if_sid>
  <match>Invalid user admin from|Invalid user administrateur from</match>
  <description>Santelia : tentative SSH sur un compte d'administration inexistant depuis $(srcip)</description>
</rule>

<rule id="100101" level="12" frequency="4" timeframe="60">
  <if_matched_sid>100100</if_matched_sid>
  <same_srcip />
  <description>Santelia : attaque ciblee sur les comptes d'administration depuis $(srcip)</description>
</rule>
```

`<if_sid>` désigne la règle parente. `frequency` et `timeframe` font de la 100101 un compteur : quatre occurrences en soixante secondes. `<same_srcip />` exige que les quatre viennent de la même adresse, sans quoi quatre utilisateurs différents déclencheraient une alerte d'attaque.

**État réel : ces deux règles ne sont pas en place.** Elles relèvent du groupe DÉTECTER. Cette section en décrit le principe pour répondre aux questions, sans revendiquer une manipulation non faite.

**Le test sans attaque.** `wazuh-logtest` rejoue une ligne de journal et affiche les trois phases : décodage, prétraitement, correspondance. On l'utilise **avant** de redémarrer, parce qu'une règle mal formée peut empêcher le serveur de démarrer, ou rester sans effet sans le signaler.

## 8. MITRE ATT&CK

Le référentiel classe chaque technique par **tactique** — le but — et par **technique** — la méthode. Les règles portent déjà les identifiants, rien à configurer.

| Tactique | Occurrences | Ce que ça veut dire |
| --- | --- | --- |
| **Credential Access** | **18** | tentative d'obtention d'identifiants |
| **Lateral Movement** | **9** | déplacement vers une autre machine |

**La seconde est la plus instructive** : le détecteur identifie le **but** de la séquence, pas seulement des échecs.

**T1110** : *Brute Force*, tactique Credential Access. Essais systématiques d'identifiants : devinette, cassage, pulvérisation, réutilisation de fuites.

---

# Thème 2 · Contrôler

## 9. L'audit de configuration

**Un benchmark CIS** est un guide de durcissement public et versionné, ici le **CIS Debian Linux 12 v1.1.0** : une liste de contrôles vérifiables, chacun avec sa justification et sa remédiation. Le **score** est le pourcentage de contrôles satisfaits parmi ceux réellement applicables.

<figure>
  <img src="figures/fig-38-partie-b-sca-synthese.png" alt="Synthèse du contrôle de conformité CIS Debian 12 sur l'agent pve-a">
  <figcaption>Référentiel CIS Debian Linux 12 v1.1.0 : 74 règles satisfaites, 111 non satisfaites, 22 sans objet, score de 40 %, relevé le 10 décembre à 02:26:33.</figcaption>
</figure>

| Élément | Relevé |
| --- | --- |
| Satisfaites | **74** |
| Non satisfaites | **111** |
| Sans objet | **22** |
| Total | **207 contrôles** |
| Score | **40 %**, sur les **185** règles applicables |

**Précaution de calcul.** 40 % se calcule sur 185, pas sur 207 : les 22 règles sans objet ne comptent ni au numérateur ni au dénominateur.

**Ce n'est pas un échec, c'est une mesure de départ.** Une machine qui n'applique pas la moitié d'un référentiel connu n'est pas mal configurée : elle est configurée par défaut.

**Pourquoi ne pas tout appliquer sur Proxmox.** Un nœud d'hyperviseur n'est pas un serveur applicatif. Désactiver la connexion root en SSH coupe les échanges entre nœuds et fait perdre le quorum. Un pare-feu local filtre aussi le trafic interne du cluster. Séparer `/tmp` ou `/home` n'a aucun sens. Le référentiel ignore le rôle de la machine : c'est à l'auditeur de trier.

## 10. L'inventaire

Le module relève le matériel, le système, les paquets, les ports et les processus, puis l'envoie au serveur. Sur ce lab, l'agent 001 remonte **2 cœurs, 5,8 Go, un Intel i5-8500 et le nom d'hôte `pve-a`**, sans aucune saisie.

## 11. Les vulnérabilités

Le serveur croise l'inventaire des paquets avec une base de CVE tenue par Wazuh, téléchargée depuis Internet.

<figure>
  <img src="figures/fig-40-partie-b-vulnerabilites.png" alt="Détection de vulnérabilités sur l'agent pve-a">
  <figcaption>3 vulnérabilités critiques, 20 élevées, 44 moyennes et 8 faibles, soit 75 détections. Le paquet <code>libxml2</code> en concentre 14 à lui seul.</figcaption>
</figure>

| Sévérité | Nombre |
| --- | --- |
| Critique | **3** |
| Élevée | **20** |
| Moyenne | 44 |
| Faible | 8 |
| **Total** | **75** |

**Wazuh contre OpenVAS.** OpenVAS observe depuis le réseau, sans authentification, comme un attaquant : services exposés, bannières, protocoles faibles. Wazuh lit les paquets installés depuis l'intérieur : failles des logiciels, exposés ou non. Ici, OpenVAS a relevé un **algorithme MAC faible en SSH**, que Wazuh ne voit pas. Wazuh a relevé **75 CVE**, dont 3 critiques, qu'OpenVAS n'a pas remontées. Les deux sont complémentaires.

---
---

# Thème 3 · Réagir

## 12. La surveillance des fichiers

| Mode | Comportement | Coût |
| --- | --- | --- |
| Périodique | scan complet toutes les douze heures | une modification peut attendre douze heures |
| **Temps réel** | le noyau prévient l'agent | alerte en quelques secondes |
| Who-data | temps réel + quel utilisateur, quel programme | nécessite auditd |

```xml
<directories realtime="yes" report_changes="yes" check_all="yes">/srv/santelia/dossiers</directories>
```

`realtime` signale à l'instant. `report_changes` donne le texte avant et après. `check_all` vérifie empreinte, taille, permissions, propriétaire et dates.

**L'option qui change tout est `report_changes`.** Sans elle, on sait qu'un fichier a bougé. Avec elle, on sait quelle valeur a été remplacée. C'est la différence entre constater et enquêter.

## 13. Ce que produit la surveillance

<figure>
  <img src="figures/fig-33-wazuh-alertes-550-554-553.png" alt="Les trois alertes de surveillance de fichiers dans le tableau de bord">
  <figcaption>Trois actions, trois alertes en six secondes : modification, ajout, suppression.</figcaption>
</figure>

| Règle | Sens | Niveau | Pourquoi |
| --- | --- | --- | --- |
| **554** | ajout | 5 | un fichier de plus n'est pas suspect en soi |
| **550** | modification | **7** | toucher au contenu est plus grave qu'en créer |
| **553** | suppression | **7** | la suppression peut effacer une trace |

**Pour Santélia** : repérer la modification d'un fichier de configuration sensible, ou des centaines de fichiers patients modifiés d'un coup — la signature d'un rançongiciel.

## 14. La réponse active

Le serveur voit une alerte, décide, et ordonne à l'agent d'exécuter une commande. Ici `firewall-drop`, qui bloque l'adresse source.

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

`command` est l'action. `location local` l'exécute **sur la machine attaquée**. `rules_id` choisit les alertes qui déclenchent. `timeout` fixe la durée avant annulation.

**La décision est centralisée, l'exécution est locale.** Le serveur ne touche jamais au pare-feu : il envoie un ordre, l'agent agit.

**Une seule règle, pas trois.** Le déclenchement sur `5763` seule évite deux réponses concurrentes. Ce point a coûté une heure, il est expliqué plus bas.

## 15. La mesure

Dix mots de passe, quatre connexions parallèles, contre le compte `root`. Le nœud porte `MaxAuthTries 3` depuis l'audit : après trois refus, sshd coupe la session, ce qui produit la règle 5763 en niveau 10.

| Heure | Événement |
| --- | --- |
| **15:12:22** | attaque lancée |
| **15:12:24** | règle 5763, niveau 10 |
| **15:12:26** | blocage exécuté |
| **15:15:26** | blocage levé automatiquement |

```
$ iptables -S INPUT | grep 192.168.1.245
-A INPUT -s 192.168.1.245/32 -j DROP
```

Trois minutes plus tard, sans intervention, plus aucune ligne.

<figure>
  <img src="figures/fig-35-wazuh-blocage-wazuh.png" alt="Alerte de blocage dans le tableau de bord Wazuh">
  <figcaption>La règle 651 « Host Blocked » apparaît deux secondes après la détection.</figcaption>
</figure>

| Indicateur | Valeur |
| --- | --- |
| Attaque → blocage | **4 secondes** |
| Durée du blocage | **180 secondes** |
| Décision humaine | **aucune** |

---

---

# Les six modules complémentaires

## 16. Rootkits et logiciels malveillants

Rootcheck cherche un état **anormal qui n'a jamais bougé** : un rootkit installé il y a six mois ne déclenchera jamais d'alerte d'intégrité, puisque plus rien ne change.

| Élément | Relevé |
| --- | --- |
| Activation | `disabled no` |
| Contrôles | **8 sur 8** |
| Fréquence | **43 200 s, soit douze heures** |
| Exécution constatée | **01:25:23 → 01:25:46**, soit 23 secondes |
| Alertes produites | **aucune** |

Le module vit : il scanne, et il scanne au démarrage. Mais sa fenêtre d'aveuglement est de douze heures, alors qu'un scan coûte **23 secondes**. Passer à une fréquence horaire est une préconisation chiffrée.

## 17. Surveillance de commandes

Wazuh exécute une commande à intervalle régulier et signale un changement de sortie.

**Trois commandes sont déclarées d'usine**, toutes les six minutes : `df -P`, un `netstat -tulpn` filtré, `last -n 20`.

```
$ docker exec single-node-wazuh.manager-1 sh -c "command -v df; command -v last; command -v netstat"
/usr/bin/df
```

Seul `df` existe. **`netstat` et `last` sont absents de l'image** : ces deux blocs s'exécutent dans le vide depuis l'installation, sans qu'aucune erreur ne remonte.

**Le constat :** une surveillance qui a l'air branchée est plus dangereuse qu'une surveillance absente, parce que personne ne va la vérifier.

Un quatrième bloc a été ajouté pour tester le mécanisme. Il a fallu **recréer** le conteneur, et non le redémarrer : `docker compose restart` relance sur la copie faite à la création, `wazuh-control restart` réinitialise le fichier, seule la recréation relit la source.

Le bloc a bien été chargé, mais un changement de sortie ne produit **ni alerte ni archive** : l'événement est classé à un niveau qui ne remonte pas. Le module détecte, il ne réveille personne sans règle.

## 18. Conformité réglementaire

Chaque règle porte des étiquettes : RGPD, PCI DSS, NIST 800-53, TSC, HIPAA. Rien à configurer, l'information est déjà dans les alertes.

**Pour Santélia**, le sujet dépasse le RGPD : l'hébergement de données de santé en France relève de la certification **HDS**.

## 19. Cloud et conteneurs

Des modules lisent les journaux d'AWS, Azure, Google Cloud, Microsoft 365, GitHub ou Docker par leur interface de programmation.

**Preuve disponible : aucune.** Pas de compte cloud dans ce lab. Le module est une capacité disponible, hors périmètre.

## 20. Intégrations et notifications

Le serveur appelle un outil externe au-delà d'un niveau choisi : courriel, Slack, PagerDuty, VirusTotal.

**Preuve disponible : aucune, et c'est un écart assumé. Aucune notification n'est configurée : l'alerte s'arrête à l'écran.**

C'est le module le plus important des six. La chaîne complète est : détecter, **alerter un humain**, agir. Ce lab va jusqu'à l'action, mais le maillon de la notification manque.

## 21. Gestion des agents

<figure>
  <img src="figures/fig-37-partie-b-agent-actif.png" alt="Fiche de l'agent 001, actif, avec son inventaire système">
  <figcaption>L'agent 001 : actif, inventaire remonté seul, date d'enregistrement au 10 décembre à 02:26:03.</figcaption>
</figure>

| Élément | Relevé |
| --- | --- |
| Agent | **001**, `pve-a` |
| État | **active** |
| Inventaire | 2 cœurs, 5,8 Go, Intel i5-8500 |
| Adresse enregistrée côté serveur | **`any`** |

**Ce que la fiche affiche, et ce qu'elle n'affiche pas.** L'interface montre `192.168.1.151`, la dernière adresse connue, pas la restriction d'enrôlement. Celle-ci vaut `any` sur le serveur : aucune restriction d'origine. Un attaquant pourrait injecter de faux journaux pour masquer son activité.

**Après reconstruction.** Les conteneurs ont été supprimés puis recréés. L'agent est revenu actif seul, mais la date prouve qu'il s'est **réenrôlé** : le serveur avait perdu son registre, et l'agent dispose d'un réenrôlement automatique. C'est une propriété d'exploitation utile, qui évite de repasser sur chaque machine.

---

# Points de vigilance

| # | Constat | Mesure appliquée |
| --- | --- | --- |
| 1 | **Deux règles de déclenchement produisent deux réponses concurrentes** | une seule règle de corrélation par réponse active |
| 2 | La règle 651 prouve que le binaire a été appelé, pas que le blocage a eu lieu | contrôle sur la machine avec `iptables -S` |
| 3 | L'agent accepte un enrôlement depuis n'importe quelle adresse | filtrer et chiffrer le port d'enrôlement |
| 4 | L'indexeur est publié sur toutes les interfaces par défaut | publication ramenée à la boucle locale |
| 5 | **Deux blocs de commandes appellent un binaire absent** | vérifier le binaire avant de déclarer la commande |
| 6 | **Modifier la configuration dans le conteneur ne sert à rien** | modifier le dépôt, puis recréer |
| 7 | Aucune notification configurée | module des intégrations à mettre en œuvre |

**Le n° 1 est le plus coûteux, et il n'est dans aucune documentation.** Avec trois identifiants dont une règle à déclenchement multiple, l'attaque produit deux alertes simultanées. Le journal montre deux `add` suivis de deux `abort` : le gestionnaire annule les deux, le pare-feu reste vide. **Et la console affichait « Host Blocked ».**

**Le n° 2 en découle.** Un tableau de bord n'est pas une preuve d'effet : il rapporte ce que le binaire a dit, pas ce que le système a fait.

---

# Ce que cette brique apporte

| Apport | Détail |
| --- | --- |
| Une chaîne complète | détecter, contrôler, agir sans humain |
| Une détection qui va jusqu'à l'action | l'alerte produit un effet mesurable et réversible |
| La preuve du retour à la normale | le blocage est levé seul |
| Une couverture réglementaire affichée | RGPD, NIST 800-53, PCI DSS |
| Trois constats introuvables ailleurs | binaire absent, configuration écrasée, événement non archivé |

**Le lien avec Santélia.** Une force brute sur un serveur de clinique serait détectée en 2 secondes et bloquée en 4, sans attendre un technicien. Et le retour automatique évite qu'une protection ne devienne elle-même une panne.

---

# Les six réponses aux questions croisées

**DÉTECTER 1 — simple, enfant, corrélation ?**
La simple reconnaît un type de ligne : 5710 sur un compte inexistant. L'enfant hérite par `<if_sid>` et ajoute une condition : la 100100 est la 5710 limitée aux comptes d'administration. La corrélation compte les répétitions : la 100101 attend quatre 100100 en soixante secondes, même source. Reconnaître, préciser, compter.

**DÉTECTER 2 — à quoi sert `wazuh-logtest` ?**
Il rejoue une ligne de journal et affiche les trois phases : décodage, prétraitement, correspondance. On l'utilise avant de redémarrer parce qu'une règle mal formée bloque le démarrage, ou reste sans effet sans le signaler.

**DÉTECTER 3 — T1110 ?**
*Brute Force*, tactique Credential Access : essais systématiques d'identifiants. Ici, 21 échecs et 18 occurrences de Credential Access.

**CONTRÔLER 1 — benchmark CIS et score SCA ?**
Un guide de durcissement public et versionné. Le score est le pourcentage de contrôles satisfaits parmi les applicables : 74 satisfaits, 111 échoués, 22 sans objet, soit 40 % sur 185 et non sur 207.

**CONTRÔLER 2 — pourquoi ne pas tout appliquer sur Proxmox ?**
Parce que certains contrôles cassent le cluster : couper la connexion root en SSH fait perdre le quorum, un pare-feu local filtre le trafic interne, séparer `/tmp` n'a pas de sens.

**CONTRÔLER 3 — Wazuh contre OpenVAS ?**
OpenVAS voit depuis le réseau, comme un attaquant : services exposés, protocoles faibles. Wazuh lit les paquets installés depuis l'intérieur. Ici, OpenVAS a trouvé un MAC faible en SSH, Wazuh 75 CVE dont 3 critiques. Complémentaires.

---

# Annexe — relevés bruts

```
manager   466.7MiB / 15.51GiB
dashboard 177.6MiB / 15.51GiB
indexer   1.583GiB / 15.51GiB

LISTEN  0.0.0.0:8444      tableau de bord
LISTEN  127.0.0.1:9200    indexeur, boucle locale
```

```
Monitoring path: '/srv/santelia/dossiers', with options 'size | permissions |
owner | group | mtime | inode | hash_sha256 | report_changes | realtime'
```

```
14:41:51  rule 550  Integrity checksum changed.   level 7
14:41:54  rule 554  File added to the system.     level 5
14:41:57  rule 553  File deleted.                 level 7
```

```
1c1
< acces_admin=192.168.1.1
---
> acces_admin=192.168.1.50
```

```
15:12:26  firewall-drop: "command":"add"    "id":"5763"  "srcip":"192.168.1.245"
15:15:26  firewall-drop: "command":"delete" "id":"5763"
```

```
Conformité      : 74 réussies · 111 échouées · 22 sans objet · score 40 %
Vulnérabilités  : 3 critiques · 20 élevées · 44 moyennes · 8 faibles
rootcheck       : 8 contrôles · 43200 s · scan 01:25:23 → 01:25:46 · 0 alerte
agents          : 001 · pve-a · IP any · Active
```

---

*Documentation technique — brique 03, trois thèmes et modules complémentaires.*
