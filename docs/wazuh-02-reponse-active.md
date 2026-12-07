# Santélia — Supervision : surveillance des fichiers et réponse active

> Brique 03 — Wazuh, volet réaction. Savoir qu'un fichier sensible a bougé, puis bloquer l'attaquant sans attendre un humain.
> 07/12/2026

---

## 1. Objet

Le volet précédent installait la détection : une attaque par force brute était reconnue, qualifiée et rattachée à une technique d'attaque connue. Ce document va deux crans plus loin.

D'abord, savoir qu'un fichier sensible a été touché, et quoi exactement a changé. Ensuite, laisser la plateforme réagir seule : bloquer l'attaquant pendant quelques minutes, sans qu'un technicien ait à intervenir.

C'est la réponse à la question que tout le monde pose après avoir vu une alerte : **et maintenant, on fait quoi ?**

---

## 2. La surveillance de l'intégrité des fichiers

L'agent calcule une empreinte de chaque fichier surveillé, puis la compare à la précédente. Trois modes existent :

| Mode | Comportement | Coût |
| --- | --- | --- |
| Périodique | un scan complet toutes les douze heures par défaut | invisible pour l'utilisateur, mais une modification peut attendre douze heures |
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

L'agent confirme les options retenues au redémarrage :

```
$ grep "santelia/dossiers" /var/ossec/logs/ossec.log | tail -2

Monitoring path: '/srv/santelia/dossiers', with options 'size | permissions | owner |
group | mtime | inode | hash_md5 | hash_sha1 | hash_sha256 | report_changes | realtime'
Directory set for real time monitoring: '/srv/santelia/dossiers'
```

**L'option qui change tout est `report_changes`.** Sans elle, on sait qu'un fichier a bougé. Avec elle, on sait quelle valeur a été remplacée. Sur un fichier de configuration d'accès, c'est la différence entre constater et enquêter.

---

## 3. Ce que produit la surveillance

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

Les niveaux ne sont pas décoratifs : ils classent la gravité, et c'est sur eux que se branchent les réactions automatiques.

Le détail de l'alerte 550, en vue tableau du tableau de bord, montre le contenu avant et après, grâce à `report_changes` :

<figure>
  <img src="figures/fig-34-wazuh-alerte-550-diff.png" alt="Détail de l'alerte 550 avec le champ syscheck.diff">
  <figcaption>Le champ <code>syscheck.diff</code> donne l'ancienne et la nouvelle valeur du fichier.</figcaption>
</figure>

La même alerte porte la technique **T1565.001 — Stored Data Manipulation**, tactique **Impact**, ainsi que les étiquettes RGPD, NIST 800-53 et PCI DSS. Une modification de données stockées est bien une technique d'impact, et la plateforme la nomme comme telle.

---

## 4. La réponse active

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

**Une seule règle, pas trois.** Le déclenchement sur `5763` seule, et non sur un ensemble, évite deux réponses actives concurrentes. Ce point est détaillé au paragraphe 6, il a coûté une heure de mise au point.

**Le timeout n'est pas une minuterie locale.** À l'expiration, c'est le serveur qui renvoie une seconde commande, avec le paramètre `delete`. Si le serveur tombe entre la pose et le retrait, le blocage reste en place indéfiniment.

---

## 5. La mesure

Une attaque par force brute est lancée depuis la station d'audit : dix mots de passe, quatre connexions parallèles, contre le compte `root` du nœud principal.

```
$ hydra -l root -P /tmp/mdp.txt -t 4 ssh://192.168.1.151

Hydra v9.7 starting at 2026-12-07 15:01:16
[DATA] max 4 tasks per 1 server, overall 4 tasks, 10 login tries (l:1/p:10)
[DATA] attacking ssh://192.168.1.151:22/
```

Le nœud porte `MaxAuthTries 3` depuis l'audit de sécurité : après trois refus, sshd coupe la session, ce qui produit la règle 5763 en niveau 10.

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

Et côté plateforme, la règle 651 enregistre la décision :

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

## 6. Points de vigilance

| # | Constat | Conséquence | Mesure appliquée |
| --- | --- | --- | --- |
| 1 | **Deux règles de déclenchement produisent deux réponses actives concurrentes** | la seconde annule la première, et le blocage n'a pas lieu | **une seule règle de corrélation par réponse active** |
| 2 | La règle 651 prouve que le binaire a été appelé, pas que le blocage a eu lieu | un blocage annoncé mais inexistant donne un faux sentiment de protection | contrôle systématique sur la machine avec `iptables -S`, jamais dans la console |
| 3 | Le retrait du blocage est une commande envoyée par le serveur | si le serveur tombe après la pose, le blocage reste indéfiniment | contrôle manuel du pare-feu après chaque essai |
| 4 | Un blocage automatique ne distingue pas un attaquant d'un utilisateur légitime | une fausse alerte coupe un accès en production | délai court, blocage limité à une adresse |
| 5 | L'agent exécute la commande sous le compte root | un ordre détourné agit avec les droits de l'agent | filtrer l'accès au port de l'agent, et le chiffrer |

**Le n° 1 est celui qui a coûté le plus cher, et il n'est pas dans la documentation.** Avec `rules_id` réglé sur trois identifiants dont une règle à déclenchement multiple, l'attaque a produit deux alertes simultanées. Le journal de réponse active montre alors deux `add` suivis de deux `abort` : le gestionnaire a annulé les deux exécutions, et le pare-feu est resté vide. Pendant ce temps, la console affichait « Host Blocked ».

Réduire la cible à une seule règle de corrélation a suffi : une alerte, un déclenchement, une règle de pare-feu posée.

**Le n° 2 en découle.** Un tableau de bord n'est pas une preuve d'effet. Il rapporte ce que le binaire a dit, pas ce que le système a fait.

**Le n° 4 est le plus délicat à assumer.** Une réponse automatique est une décision prise sans humain : elle peut se tromper. Le délai court et le blocage d'une seule adresse sont ce qui rend l'erreur réversible.

---

## 7. Ce que cette brique apporte au dossier

| Apport | Détail |
| --- | --- |
| Une détection qui va jusqu'à l'action | l'alerte ne reste plus dans une console, elle produit un effet mesurable sur la machine |
| La preuve du retour à la normale | le blocage est levé seul, et le contrôle le confirme |
| Un lien direct avec la gestion d'incident | la réponse active est le premier acte réflexe d'une procédure |
| Une couverture réglementaire affichée | l'alerte porte les étiquettes RGPD, NIST 800-53 et PCI DSS |

**Le lien avec Santélia est immédiat.** Le client a connu six heures de blocage. Une attaque par force brute sur un serveur de clinique serait ici bloquée en quelques secondes, sans attendre qu'un technicien prenne la main. Et le retour automatique évite qu'une mesure de protection ne devienne elle-même une panne.

---

## Annexe A — Relevés bruts

### A.1 Configuration de la surveillance

```
Monitoring path: '/srv/santelia/dossiers', with options 'size | permissions | owner |
group | mtime | inode | hash_md5 | hash_sha1 | hash_sha256 | report_changes | realtime'
Directory set for real time monitoring: '/srv/santelia/dossiers'
```

### A.2 Configuration de la réponse active

```
<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

### A.3 Alertes de surveillance de fichiers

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

### A.4 Journal de réponse active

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
