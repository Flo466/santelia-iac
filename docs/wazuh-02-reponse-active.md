# Santélia — Supervision : Wazuh, de la détection à la réaction

> Brique 03 — volet réaction. Comprendre la plateforme, savoir qu'un fichier sensible a bougé, puis bloquer l'attaquant sans attendre un humain.
> 07/12/2026

---

## 1. Objet

Le volet précédent installait la détection : une attaque par force brute était reconnue, qualifiée et rattachée à une technique d'attaque connue.

Ce document va plus loin, et couvre deux choses. D'abord le fonctionnement de la plateforme, pour qu'un lecteur qui découvre Wazuh comprenne où se situent les mécanismes décrits. Ensuite la réaction : savoir qu'un fichier sensible a été touché, et laisser la plateforme bloquer l'attaquant seule, sans qu'un technicien ait à intervenir.

C'est la réponse à la question que tout le monde pose après avoir vu une alerte : **et maintenant, on fait quoi ?**

---

## 2. L'architecture de la plateforme

Quatre composants, et un rôle distinct pour chacun.

| Composant | Rôle | Où |
| --- | --- | --- |
| **Agent** | collecte les journaux, surveille les fichiers, exécute les ordres de réaction | sur chaque machine surveillée |
| **Serveur** | reçoit, décode, applique les règles, produit les alertes, pilote la réaction | machine de supervision |
| **Indexeur** | stocke les alertes et permet la recherche | même machine que le serveur |
| **Tableau de bord** | l'interface de lecture | même machine, port 8444 |

Sur ce lab, les trois derniers tournent en conteneurs, sur une machine physique distincte du cluster surveillé. La mesure de mémoire le confirme : **l'indexeur est le plus gourmand des trois**, avec 1,58 Gio contre 466 Mio pour le serveur et 177 Mio pour le tableau de bord.

Les ports disent qui parle à qui :

| Port | Usage | Sens |
| --- | --- | --- |
| 1514 | envoi des événements | agent → serveur |
| 1515 | enrôlement de l'agent, une seule fois | agent → serveur |
| 55000 | interface de programmation | tableau de bord ou script → serveur |
| **9200** | indexeur | serveur → indexeur, **boucle locale uniquement** |
| 8444 | tableau de bord | navigateur → interface |

**Un détail qui n'est pas un défaut** : l'indexeur n'écoute qu'en `127.0.0.1`. Il n'est pas joignable depuis le réseau, ce qui évite d'exposer la base des journaux. Cette restriction est un choix de déploiement, pas le comportement par défaut de la pile.

---

## 3. Le trajet d'un événement

Sept étapes, de l'écriture d'une ligne de journal jusqu'à son affichage.

1. un programme écrit une ligne de journal sur la machine surveillée
2. l'agent la transmet au serveur
3. le décodeur la découpe en champs : programme, adresse, utilisateur
4. les règles cherchent une correspondance et attribuent un niveau de 0 à 15
5. une alerte est créée
6. elle est rangée dans l'indexeur
7. elle s'affiche dans le tableau de bord

**Le meilleur moyen de le vérifier est de provoquer un événement et de le chercher aux deux bouts.** Une simple connexion SSH produit une ligne dans le journal de la machine, puis trois alertes côté plateforme :

<figure>
  <img src="figures/fig-36-wazuh-trajet-evenement.png" alt="Trois alertes produites par une seule connexion SSH">
  <figcaption>Une connexion SSH, trois alertes en treize millisecondes : le service, puis la session ouverte, puis la session fermée.</figcaption>
</figure>

| Heure | Règle | Description |
| --- | --- | --- |
| 15:51:28.691 | 5715 | sshd: authentication success |
| 15:51:28.692 | 5501 | PAM: Login session opened |
| 15:51:28.704 | 5502 | PAM: Login session closed |

**Ce n'est pas un défaut de mesure.** Trois couches observent le même événement : le service d'authentification, puis la bibliothèque de session qui l'ouvre, puis celle qui la referme. Le détecteur les agrège au lieu d'en choisir une.

**Et si une alerte n'apparaît pas**, la méthode consiste à chercher où le trajet s'arrête : l'événement n'est pas écrit, l'agent ne l'envoie pas, le décodeur ne le comprend pas, ou aucune règle ne correspond. Dans ce lab, deux fausses alertes ont eu cette origine : une plage de temps mal réglée dans l'interface, et un filtre de commande trop restrictif qui masquait la bonne ligne.

---

## 4. Les niveaux d'alerte

Chaque règle attribue une gravité, de 0 à 15.

| Niveau | Signification |
| --- | --- |
| 0 | ignoré |
| 2 à 4 | information |
| 5 à 7 | échec isolé |
| 8 à 11 | événement important |
| 12 à 15 | grave : attaque probable ou réussie |

Voici les niveaux réellement observés sur ce lab :

| Règle | Niveau | Catégorie | Ce que c'est |
| --- | --- | --- | --- |
| 5501, 5502, 5715 | 3 | information | session ouverte, connexion réussie |
| 554 | 5 | échec isolé | fichier ajouté |
| **550, 553** | **7** | échec isolé, limite haute | fichier modifié ou supprimé |
| 5758 | 8 | événement important | nombre de tentatives dépassé |
| **5763, 2502** | **10** | événement important | force brute corrélée |

**Aucune alerte de niveau 12 à 15 n'a été atteinte**, et c'est cohérent : ce niveau demande une attaque probable ou réussie, soit une fréquence que dix mots de passe n'atteignent pas, soit une authentification qui aboutit après les échecs.

Les niveaux ne sont pas décoratifs. Ils classent la gravité, et c'est sur eux que se branchent les réactions automatiques et les notifications.

---

## 5. Les champs d'une alerte

Une alerte n'est pas un message, c'est une structure.

| Champ | Exemple observé | À quoi il sert |
| --- | --- | --- |
| `rule.id` | 550 | quelle règle a reconnu l'événement |
| `rule.level` | 7 | la gravité |
| `rule.description` | Integrity checksum changed. | la lecture en clair |
| `agent.name` | pve-a | quelle machine a envoyé |
| `data.srcip` | 192.168.1.245 | d'où vient l'action |
| `data.dstuser` | root | quel compte est visé |
| `full_log` | la ligne d'origine | la preuve brute |
| `syscheck.diff` | l'ancienne et la nouvelle valeur | ce qui a changé dans le fichier |
| `rule.mitre` | T1565.001, tactique Impact | la technique d'attaque |
| `rule.gdpr` | II_5.1.f | l'article de conformité concerné |

**Les champs dépendent du type d'alerte, et c'est un piège de filtrage.** Une alerte de surveillance de fichiers n'a ni adresse source ni compte visé : le changement vient de la machine elle-même. Une alerte d'authentification les a. Chercher du FIM avec un filtre sur `data.srcip` ne renvoie donc rien, et ce n'est pas une absence d'activité.

---

## 6. La surveillance de l'intégrité des fichiers

L'agent calcule une empreinte de chaque fichier surveillé, puis la compare à la précédente. Trois modes existent :

| Mode | Comportement | Coût |
| --- | --- | --- |
| Périodique | un scan complet toutes les douze heures par défaut | invisible, mais une modification peut attendre douze heures |
| **Temps réel** | le noyau prévient l'agent au moment du changement | une alerte en quelques secondes |
| Who-data | temps réel, plus le nom de l'utilisateur et du programme | nécessite auditd, plus lourd à mettre en place |

Le mode retenu est le temps réel, sur un dossier dédié. La déclaration tient en une ligne, dans le bloc `<syscheck>` de l'agent :

```xml
<directories realtime="yes" report_changes="yes" check_all="yes">/srv/santelia/dossiers</directories>
```

| Option | Ce qu'elle apporte |
| --- | --- |
| `realtime="yes"` | la modification est signalée à l'instant, pas au prochain scan |
| `report_changes="yes"` | l'alerte contient le texte avant et après, donc ce qui a changé |
| `check_all="yes"` | tout est vérifié : empreinte, taille, permissions, propriétaire, dates |

L'agent confirme les options retenues à son redémarrage :

```
$ grep "santelia/dossiers" /var/ossec/logs/ossec.log | tail -2

Monitoring path: '/srv/santelia/dossiers', with options 'size | permissions | owner |
group | mtime | inode | hash_md5 | hash_sha1 | hash_sha256 | report_changes | realtime'
Directory set for real time monitoring: '/srv/santelia/dossiers'
```

**L'option qui change tout est `report_changes`.** Sans elle, on sait qu'un fichier a bougé. Avec elle, on sait quelle valeur a été remplacée. Sur un fichier de configuration d'accès, c'est la différence entre constater et enquêter.

---

## 7. Ce que produit la surveillance

Trois actions possibles sur un fichier, trois alertes distinctes, trois niveaux de gravité.

<figure>
  <img src="figures/fig-33-wazuh-alertes-550-554-553.png" alt="Les trois alertes de surveillance de fichiers dans le tableau de bord">
  <figcaption>Trois actions, trois alertes en six secondes : modification, ajout, suppression.</figcaption>
</figure>

| Règle | Sens | Niveau | Pourquoi ce niveau |
| --- | --- | --- | --- |
| **554** | fichier ajouté | 5 | un fichier de plus n'est pas suspect en soi |
| **550** | fichier modifié | **7** | toucher au contenu est plus grave qu'en créer un |
| **553** | fichier supprimé | **7** | la suppression peut effacer une trace |

Le détail de l'alerte 550, en vue tableau, montre le contenu avant et après grâce à `report_changes` :

<figure>
  <img src="figures/fig-34-wazuh-alerte-550-diff.png" alt="Détail de l'alerte 550 avec le champ syscheck.diff">
  <figcaption>Le champ <code>syscheck.diff</code> donne l'ancienne et la nouvelle valeur du fichier.</figcaption>
</figure>

La même alerte porte la technique **T1565.001 — Stored Data Manipulation**, tactique **Impact**, ainsi que les étiquettes RGPD, NIST 800-53 et PCI DSS. Une modification de données stockées est bien une technique d'impact, et la plateforme la nomme comme telle.

---

## 8. La réponse active

Le serveur voit une alerte, décide, et ordonne à l'agent d'exécuter une commande. Ici : `firewall-drop`, qui ajoute une règle de pare-feu bloquant l'adresse source.

Bloc ajouté dans la configuration du serveur, avant la dernière balise `</ossec_config>` :

```xml
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

| Balise | Ce qu'elle décide |
| --- | --- |
| `command` | l'action exécutée, ici un blocage de pare-feu |
| `location local` | l'action s'exécute **sur la machine attaquée**, pas ailleurs |
| `rules_id` | les alertes qui déclenchent l'action — on ne réagit pas à tout |
| `timeout` | la durée avant annulation automatique |

**La décision est centralisée, l'exécution est locale.** Le serveur ne touche jamais au pare-feu de la machine visée : il envoie un ordre, et c'est l'agent qui agit.

**Une seule règle, pas trois.** Le déclenchement sur `5763` seule, et non sur un ensemble, évite deux réponses actives concurrentes. Ce point a coûté une heure de mise au point, il est détaillé au paragraphe 10.

**Le timeout n'est pas une minuterie locale.** À l'expiration, c'est le serveur qui renvoie une seconde commande, avec le paramètre `delete`. Si le serveur tombe entre la pose et le retrait, le blocage reste en place indéfiniment.

---

## 9. La mesure

Une attaque par force brute est lancée depuis la station d'audit : dix mots de passe, quatre connexions parallèles, contre le compte `root` du nœud principal.

```
$ hydra -l root -P /tmp/mdp.txt -t 4 ssh://192.168.1.151

Hydra v9.7 starting at 2026-12-07 15:01:16
[DATA] max 4 tasks per 1 server, overall 4 tasks, 10 login tries (l:1/p:10)
[DATA] attacking ssh://192.168.1.151:22/
```

Le nœud porte `MaxAuthTries 3` depuis l'audit de sécurité du cluster : après trois refus, sshd coupe la session, ce qui produit la règle 5763 en niveau 10. Les deux chantiers se répondent, le durcissement rend la détection plus rapide.

| Heure | Événement |
| --- | --- |
| **15:12:22** | attaque lancée depuis la station d'audit |
| **15:12:24** | règle 5763 : force brute détectée, niveau 10 |
| **15:12:26** | blocage exécuté sur la machine |
| **15:15:26** | blocage levé automatiquement |
| **15:15:38** | contrôle : plus aucune règle |

Le blocage, constaté directement sur la machine :

```
$ iptables -S INPUT | grep 192.168.1.245

-A INPUT -s 192.168.1.245/32 -j DROP
```

Trois minutes plus tard, sans aucune intervention :

```
$ iptables -S INPUT | grep 192.168.1.245

(aucune ligne)
```

Et côté plateforme, la décision est enregistrée :

<figure>
  <img src="figures/fig-35-wazuh-blocage-wazuh.png" alt="Alerte de blocage dans le tableau de bord Wazuh">
  <figcaption>La règle 651 « Host Blocked by firewall-drop Active Response » apparaît deux secondes après la détection.</figcaption>
</figure>

| Indicateur | Valeur |
| --- | --- |
| Délai entre l'attaque et le blocage | **4 secondes** |
| Durée du blocage | **180 secondes** |
| Décision humaine nécessaire | **aucune** |

**Le journal de réponse active confirme la mécanique.** À la pose, l'agent reçoit une commande `add` avec l'alerte qui l'a déclenchée. À l'expiration, il reçoit une commande `delete` portant la même alerte, et retire la règle. Le serveur pilote les deux extrémités.

---

## 10. Points de vigilance

| # | Constat | Conséquence | Mesure appliquée |
| --- | --- | --- | --- |
| 1 | **Deux règles de déclenchement produisent deux réponses actives concurrentes** | la seconde annule la première, et le blocage n'a pas lieu | **une seule règle de corrélation par réponse active** |
| 2 | La règle 651 prouve que le binaire a été appelé, pas que le blocage a eu lieu | un blocage annoncé mais inexistant donne un faux sentiment de protection | contrôle systématique sur la machine avec `iptables -S`, jamais dans la console |
| 3 | Le retrait du blocage est une commande envoyée par le serveur | si le serveur tombe après la pose, le blocage reste indéfiniment | contrôle manuel du pare-feu après chaque essai |
| 4 | Un blocage automatique ne distingue pas un attaquant d'un utilisateur légitime | une fausse alerte coupe un accès en production | délai court, blocage limité à une adresse |
| 5 | L'agent exécute la commande sous le compte root | un ordre détourné agit avec les droits de l'agent | filtrer l'accès au port de l'agent, et le chiffrer |

**Le n° 1 est celui qui a coûté le plus cher, et il n'est dans aucune documentation.** Avec `rules_id` réglé sur trois identifiants dont une règle à déclenchement multiple, l'attaque a produit deux alertes simultanées. Le journal de réponse active montre alors deux `add` suivis de deux `abort` : le gestionnaire a annulé les deux exécutions, et le pare-feu est resté vide. Pendant ce temps, la console affichait « Host Blocked ».

Réduire la cible à une seule règle de corrélation a suffi : une alerte, un déclenchement, une règle de pare-feu posée.

**Le n° 2 en découle.** Un tableau de bord n'est pas une preuve d'effet. Il rapporte ce que le binaire a dit, pas ce que le système a fait.

**Le n° 4 est le plus délicat à assumer.** Une réponse automatique est une décision prise sans humain : elle peut se tromper. Le délai court et le blocage d'une seule adresse sont ce qui rend l'erreur réversible.

---

## 11. Ce que cette brique apporte au dossier

| Apport | Détail |
| --- | --- |
| Une détection qui va jusqu'à l'action | l'alerte ne reste plus dans une console, elle produit un effet mesurable sur la machine |
| La preuve du retour à la normale | le blocage est levé seul, et le contrôle le confirme |
| Un lien direct avec la gestion d'incident | la réponse active est le premier acte réflexe d'une procédure |
| Une couverture réglementaire affichée | l'alerte porte les étiquettes RGPD, NIST 800-53 et PCI DSS |

**Le lien avec Santélia est immédiat.** Le client a connu six heures de blocage. Une attaque par force brute sur un serveur de clinique serait ici bloquée en quatre secondes, sans attendre qu'un technicien prenne la main. Et le retour automatique évite qu'une mesure de protection ne devienne elle-même une panne.

---

## 12. Reproduire l'essai

Le protocole complet tient en cinq minutes, sur une machine surveillée par un agent Wazuh. Les adresses sont celles de ce lab, à adapter au vôtre.

**1. Créer le dossier et son fichier témoin**

```bash
mkdir -p /srv/santelia/dossiers
echo "acces_admin=192.168.1.1" > /srv/santelia/dossiers/config_acces.txt
```

**2. Déclarer la surveillance**

Dans `/var/ossec/etc/ossec.conf`, à l'intérieur du bloc `<syscheck>` et à côté des `<directories>` existantes :

```xml
<directories realtime="yes" report_changes="yes" check_all="yes">/srv/santelia/dossiers</directories>
```

**3. Redémarrer l'agent**

```bash
systemctl restart wazuh-agent
```

**4. Modifier le fichier**

```bash
echo "acces_admin=192.168.1.50" > /srv/santelia/dossiers/config_acces.txt
```

**5. Lire l'alerte**

Dans le tableau de bord, module Threat Hunting, filtre `rule.id:550`.

**Attendu :** la règle 550, avec le contenu avant et après grâce à `report_changes`.

**Si rien n'apparaît**, trois vérifications dans cet ordre : la plage de temps affichée dans l'interface, puis le journal de l'agent avec `grep dossiers /var/ossec/logs/ossec.log`, puis la présence de la ligne dans `ossec.conf`. Dans ce lab, deux fausses alertes venaient de la plage de temps et d'un filtre de commande trop restrictif.

**Pour aller jusqu'au blocage**, il faut ensuite configurer la réponse active sur le serveur puis lancer une attaque depuis une station dédiée. Attention : un blocage mal maîtrisé coupe un accès. Dans le doute, la règle se retire à la main avec `iptables -D INPUT -s <adresse> -j DROP`.

---

## 13. Trois questions fréquentes

**Quelle différence entre surveillance périodique et temps réel ?**

Le mode périodique refait un scan complet toutes les douze heures : une modification peut rester invisible tout ce temps. Le temps réel s'appuie sur le noyau, qui prévient l'agent au moment du changement, et l'alerte part en quelques secondes. Le coût est une surveillance continue par fichier.

**Comment fonctionne la réponse active, et à quoi sert le délai ?**

Le serveur reçoit l'alerte, décide, et envoie un ordre à l'agent de la machine attaquée. L'agent exécute le binaire, qui ajoute une règle de pare-feu bloquant l'adresse source. Le délai évite un blocage définitif : à l'expiration, le serveur renvoie une seconde commande avec le paramètre `delete`, et l'agent retire la règle. Le serveur pilote les deux extrémités.

**Quel est le risque, et comment le limiter ?**

Le blocage peut viser un utilisateur légitime ou une machine d'administration, ce qui coupe un accès en production. On le limite par un délai court, un blocage portant sur une seule adresse, et un contrôle systématique du pare-feu après chaque essai. Et surtout, on ne déclenche jamais l'action depuis la machine qui sert à administrer.

---

## Annexe A — Relevés bruts

### A.1 Architecture et ports

```
manager   466.7MiB / 15.51GiB
dashboard 177.6MiB / 15.51GiB
indexer   1.583GiB / 15.51GiB

LISTEN  0.0.0.0:8444      tableau de bord
LISTEN  0.0.0.0:1515      enrôlement des agents
LISTEN  0.0.0.0:1514      événements des agents
LISTEN  127.0.0.1:9200    indexeur, boucle locale
LISTEN  0.0.0.0:55000     API
```

### A.2 Configuration de la surveillance

```
Monitoring path: '/srv/santelia/dossiers', with options 'size | permissions | owner |
group | mtime | inode | hash_md5 | hash_sha1 | hash_sha256 | report_changes | realtime'
Directory set for real time monitoring: '/srv/santelia/dossiers'
```

### A.3 Configuration de la réponse active

```
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

### A.4 Alertes de surveillance de fichiers

```
14:41:51  rule 550  Integrity checksum changed.           level 7
14:41:54  rule 554  File added to the system.             level 5
14:41:57  rule 553  File deleted.                         level 7
```

Contenu du champ `syscheck.diff` de l'alerte 550 :

```
1c1
< acces_admin=192.168.1.1
---
> acces_admin=192.168.1.50
```

### A.5 Journal de réponse active

```
15:12:26  firewall-drop: Starting
15:12:26  ... "command":"add" ... "id":"5763" ... "srcip":"192.168.1.245"
15:12:26  firewall-drop: Ended

15:15:26  firewall-drop: Starting
15:15:26  ... "command":"delete" ... "id":"5763"
15:15:26  firewall-drop: Ended
```

---

*Documentation technique — brique 03, réaction automatique.*
