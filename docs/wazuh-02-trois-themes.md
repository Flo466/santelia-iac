# Santélia — Wazuh : détecter, contrôler, réagir

> Brique 03 — les trois thèmes du TP, du fonctionnement de la plateforme à la mesure sur le lab.
> 10 décembre 2026

---

## 1. Objet

Ce document couvre les trois thèmes de l'exploration Wazuh et les six modules complémentaires.

**Détecter** : transformer une ligne de journal en alerte qualifiée, rattachée à une technique d'attaque connue. **Contrôler** : mesurer l'état réel d'une machine, ce qu'elle contient et ce qu'elle expose. **Réagir** : savoir qu'un fichier sensible a bougé, puis bloquer l'attaquant sans attendre un humain.

Une dernière partie couvre les modules qui ne relèvent d'aucun des trois thèmes, et une autre répond aux questions croisées posées lors de la présentation.

Ce qu'il ne couvre pas : la supervision par métriques, traitée dans la brique dédiée.

Chaque thème se termine par ce qu'il démontre, et par ce qu'il ne démontre pas.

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

# Thème 1 · Détecter

## 6. L'analyse des journaux

C'est la base du SIEM : lire les journaux des systèmes et des applications, et les comparer à des règles.

L'agent lit des fichiers de `/var/log`, le journal système `journald`, ou le journal d'événements Windows. Plus de trois mille règles sont fournies d'origine : SSH, sudo, Apache, pare-feu, Windows.

L'endroit où ça se règle est l'agent, dans les blocs `<localfile>` de `/var/ossec/etc/ossec.conf`.

**Pour Santélia**, l'usage immédiat est de voir qui se connecte aux serveurs des cliniques et de repérer les échecs répétés. C'est exactement ce que la force brute du 3 décembre a produit : **21 échecs d'authentification** et 230 alertes au total, contre 209 avant l'attaque.

## 7. Les règles personnalisées

Les règles fournies couvrent le générique. Une entreprise ajoute les siennes, adaptées à ce qui compte pour elle, et des listes de valeurs connues — adresses des postes d'administration, comptes sensibles — que les règles peuvent consulter.

**Trois sortes de règles, et c'est la question qui revient à l'oral.**

| Sorte | Ce qu'elle fait | Exemple |
| --- | --- | --- |
| **Simple** | reconnaît un type de ligne, sans hériter de rien | 5710, un compte inexistant demandé en SSH |
| **Enfant** | hérite d'une règle par `<if_sid>` et ajoute une condition | 100100, la même chose sur un compte d'administration |
| **Corrélation** | compte des occurrences dans une fenêtre de temps | 100101, quatre 100100 en soixante secondes |

Voici les deux règles qu'ajouterait Santélia, telles que la fiche les propose :

```xml
<group name="santelia,ssh,">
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
</group>
```

**Ce que chaque ligne décide.** `<if_sid>` désigne la règle parente : la 100100 n'existe que si la 5710 s'est déclenchée. `<match>` ajoute une condition sur le texte de l'événement. `<if_matched_sid>` et `frequency` font de la 100101 une règle de comptage : elle attend quatre occurrences de la 100100 en `timeframe` secondes. Et `<same_srcip />` exige que les quatre viennent de la même adresse, sans quoi quatre utilisateurs différents déclencheraient une alerte d'attaque.

**L'état réel sur ce lab.** Ces deux règles **ne sont pas en place**. Elles relèvent du groupe DÉTECTER et n'ont pas été créées ici. Le travail présenté porte sur le thème RÉAGIR, et cette section en décrit le principe pour répondre aux questions, sans revendiquer une manipulation qui n'a pas été faite.

**Le test sans attaque.** `wazuh-logtest` rejoue une ligne de journal dans le moteur de règles et affiche les trois phases : décodage, prétraitement, correspondance. On l'utilise **avant** de redémarrer le serveur, parce qu'une règle mal formée dans `local_rules.xml` peut empêcher le démarrage, ou pire, rester sans effet sans le signaler.

```
$ sudo /var/ossec/bin/wazuh-logtest
Dec  7 09:15:00 pve1 sshd[2345]: Invalid user admin from 192.168.56.50 port 50122
```

Attendu : la phase 3 affiche la 100100 au premier essai, puis la 100101 au quatrième collage.

## 8. MITRE ATT&CK

Le référentiel public classe chaque technique d'attaquant par **tactique** — le but poursuivi — et par **technique** — la méthode employée. Les règles de Wazuh portent déjà ces identifiants, il n'y a donc rien à configurer.

Sur ce lab, la force brute a produit deux tactiques :

| Tactique | Occurrences | Ce qu'elle désigne |
| --- | --- | --- |
| **Credential Access** | **18** | tentatives d'obtention d'identifiants valides |
| **Lateral Movement** | **9** | déplacement d'une machine à une autre avec un compte obtenu |

**La seconde est la plus instructive.** Le détecteur ne compte pas des échecs : il identifie le **but** de la séquence, atteindre une autre machine. C'est ce qui distingue une alerte de sécurité d'un simple compteur d'erreurs.

Côté surveillance de fichiers, l'alerte 550 porte **T1565.001 — Stored Data Manipulation**, tactique **Impact**, avec les étiquettes RGPD, NIST 800-53 et PCI DSS.

**La technique à connaître pour l'oral, c'est T1110.** Elle s'appelle **Brute Force** et appartient à la tactique **Credential Access**. Le catalogue y range les essais systématiques d'identifiants : devinette de mot de passe, cassage hors ligne, pulvérisation sur plusieurs comptes, réutilisation d'identifiants fuités.

**Pour Santélia**, l'intérêt est de parler la même langue que tous les professionnels : expliquer à une direction qu'une séquence relevait de « Credential Access puis Lateral Movement » situe le projet en trois mots.

---

# Thème 2 · Contrôler

## 9. L'audit de configuration

Un moteur compare la configuration réelle de la machine à un référentiel public de durcissement, contrôle par contrôle, et rend un score.

**Ce qu'est un benchmark CIS.** Un guide de durcissement public et versionné, ici le **CIS Debian Linux 12 Benchmark v1.1.0** : une liste de contrôles vérifiables, chacun avec sa justification, sa remédiation et la commande de contrôle. Ce n'est pas une opinion, c'est un référentiel opposable devant un auditeur.

**Ce que mesure le score.** Le pourcentage de contrôles satisfaits parmi ceux réellement applicables.

<figure>
  <img src="figures/fig-38-partie-b-sca-synthese.png" alt="Synthèse du contrôle de conformité CIS Debian 12 sur l'agent pve-a">
  <figcaption>Référentiel CIS Debian Linux 12 v1.1.0 : 74 règles satisfaites, 111 non satisfaites, 22 sans objet, score de 40 %, relevé le 10 décembre à 02:26:33.</figcaption>
</figure>

| Élément | Relevé |
| --- | --- |
| Référentiel | CIS Debian Linux 12 Benchmark v1.1.0 |
| Règles satisfaites | **74** |
| Règles non satisfaites | **111** |
| Règles sans objet | **22** |
| Total | **207 contrôles** |
| Score | **40 %**, calculé sur les 185 règles applicables |

**La précaution de calcul.** Le score porte sur 185 règles et non sur 207 : les 22 règles sans objet ne comptent ni au numérateur ni au dénominateur. Mélanger les deux fausse le calcul devant un jury.

Le détail d'un échec montre ce que le moteur produit réellement : la règle, la commande de contrôle, la justification et la remédiation.

<figure>
  <img src="figures/fig-39-partie-b-sca-detail.png" alt="Détail du contrôle 33010, partition séparée pour /tmp">
  <figcaption>Contrôle 33010 : <code>/tmp</code> n'est pas une partition séparée. La fiche donne la raison, la remédiation et les conditions de contrôle, ce qui rend l'écart exploitable sans recherche externe.</figcaption>
</figure>

**La lecture qui compte.** Ce n'est pas un échec, c'est une mesure de départ. Une machine qui n'applique pas la moitié d'un référentiel connu n'est pas mal configurée : elle est configurée par défaut.

**Pourquoi il ne faut pas tout appliquer sur un nœud Proxmox.** Un nœud d'hyperviseur n'est pas un serveur applicatif, et certains contrôles cassent le cluster. Désactiver la connexion root en SSH coupe les échanges entre nœuds et fait perdre le quorum. Activer un pare-feu local filtre aussi le trafic interne du cluster, donc le quorum, la migration et la gestion de disponibilité. Séparer `/tmp` ou `/home` n'a aucun sens sur un hyperviseur. Le référentiel ignore le rôle de la machine : c'est à l'auditeur de trier, et c'est le rôle de la colonne « à vérifier ».

**La correction faite sur ce lab.** `MaxAuthTries` ramené de 6 à 3, vérifié par `sshd -T`, sans interruption de service et sans perte de quorum. La directive existait dans le fichier mais était **commentée** : elle n'avait aucun effet avant d'être décommentée.

**Pour Santélia**, le score sert à prouver aux auditeurs — certification HAS, RGPD — que les serveurs sont durcis, et à suivre la progression dans le temps.

## 10. L'inventaire du système

Le module d'inventaire relève régulièrement le matériel, le système, les logiciels installés, les ports ouverts, les processus et les cartes réseau de chaque machine, puis l'envoie au serveur.

Sur ce lab, l'inventaire de l'agent 001 remonte **deux cœurs, 5,8 Go de mémoire, un Intel i5-8500 et le nom d'hôte `pve-a`**, sans aucune saisie.

**Pour Santélia**, l'usage est de savoir ce qui tourne réellement sur les serveurs sans se connecter à chacun, et de comparer avec le scan réseau : un port ouvert vu par l'inventaire et absent du scan mérite une explication.

## 11. La détection des vulnérabilités

Le serveur croise l'inventaire des paquets avec une base de CVE tenue par Wazuh, téléchargée depuis Internet. Le serveur doit donc avoir un accès sortant.

<figure>
  <img src="figures/fig-40-partie-b-vulnerabilites.png" alt="Détection de vulnérabilités sur l'agent pve-a">
  <figcaption>3 vulnérabilités critiques, 20 élevées, 44 moyennes et 8 faibles sur le nœud principal, soit 75 détections. Le paquet <code>libxml2</code> en concentre 14 à lui seul.</figcaption>
</figure>

| Sévérité | Nombre |
| --- | --- |
| Critique | **3** |
| Élevée | **20** |
| Moyenne | 44 |
| Faible | 8 |
| **Total** | **75** |

Les paquets les plus exposés sont `libxml2` avec quatorze détections, puis la famille `gnutls` avec quatre chacune.

**Pourquoi Wazuh et OpenVAS ne trouvent pas la même chose, et c'est la question à préparer.** Ils ne regardent pas du même endroit. OpenVAS observe la machine **depuis le réseau**, sans authentification, comme un attaquant : il voit les services exposés, les bannières et les protocoles faibles. Wazuh lit l'inventaire des paquets **depuis l'intérieur** et le croise avec une base de CVE : il voit les failles des logiciels installés, exposés ou non.

La preuve est dans ce lab. OpenVAS a relevé un **algorithme MAC faible en SSH**, une faiblesse de configuration que Wazuh ne voit pas. Wazuh a relevé **75 CVE sur les paquets**, dont 3 critiques, qu'OpenVAS n'a pas remontées. Les deux outils sont complémentaires, aucun ne remplace l'autre.

**Pour Santélia**, le résultat est une liste de correctifs à appliquer par ordre de priorité, avec le paquet concerné.

---

# Thème 3 · Réagir

## 12. La surveillance de l'intégrité des fichiers

L'agent calcule une empreinte de chaque fichier surveillé, puis la compare à la précédente. Trois modes existent.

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

## 13. Ce que produit la surveillance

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

Le détail de l'alerte 550 montre le contenu avant et après grâce à `report_changes` :

<figure>
  <img src="figures/fig-34-wazuh-alerte-550-diff.png" alt="Détail de l'alerte 550 avec le champ syscheck.diff">
  <figcaption>Le champ <code>syscheck.diff</code> donne l'ancienne et la nouvelle valeur du fichier.</figcaption>
</figure>

La même alerte porte la technique **T1565.001 — Stored Data Manipulation**, tactique **Impact**, ainsi que les étiquettes RGPD, NIST 800-53 et PCI DSS.

**Pour Santélia**, c'est le module qui prépare la gestion d'incident : repérer la modification d'un fichier de configuration sensible, ou des centaines de fichiers patients modifiés d'un coup — la signature d'un rançongiciel.

## 14. La réponse active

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

**Une seule règle, pas trois.** Le déclenchement sur `5763` seule, et non sur un ensemble, évite deux réponses actives concurrentes. Ce point a coûté une heure de mise au point, il est détaillé plus bas.

**Le timeout n'est pas une minuterie locale.** À l'expiration, c'est le serveur qui renvoie une seconde commande, avec le paramètre `delete`. Si le serveur tombe entre la pose et le retrait, le blocage reste en place indéfiniment.

## 15. La mesure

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

# Les six modules complémentaires

Ces modules ne sont explorés par aucun des trois groupes, mais ils peuvent être cités à l'oral. Trois sont démontrés ici, un est documenté comme capacité, deux sont annoncés comme des écarts.

## 16. Détection de rootkits et de logiciels malveillants

Rootcheck cherche un état **anormal qui n'a jamais bougé**. Un rootkit installé il y a six mois ne déclenchera jamais d'alerte d'intégrité, puisque plus rien ne change. Là où la surveillance d'intégrité observe les changements, Rootcheck compare la machine à des signatures et vérifie des cohérences système. Wazuh peut aussi s'appuyer sur VirusTotal, YARA, ou les journaux d'un antivirus.

| Élément | Relevé |
| --- | --- |
| Activation | `disabled no`, module actif |
| Contrôles | huit sur huit : fichiers, chevaux de Troie, périphériques, cohérences système, processus, ports, interfaces |
| Signatures | deux listes chargées, rootkits connus et chevaux de Troie |
| Fréquence | **43 200 secondes, soit douze heures** |
| Exécution constatée | démarrage **01:25:23**, fin **01:25:46** |
| Durée d'un scan complet | **23 secondes** |
| Alertes produites | **aucune** |

**Deux lectures.** Le module vit : il scanne réellement, et il scanne au démarrage. Mais sa fenêtre d'aveuglement est de douze heures, le temps pour une compromission d'agir et d'effacer ses traces. Or un scan complet coûte **23 secondes** : passer à une fréquence horaire est une préconisation chiffrée, pas une intuition.

**Pour Santélia**, c'est le module qui répond à « et si quelqu'un s'était installé avant nous ».

## 17. Surveillance de commandes

Wazuh exécute une commande à intervalle régulier, lit sa sortie, et signale un changement. Le résultat est traité comme une ligne de journal.

Trois commandes sont déclarées d'usine, toutes les six minutes : `df -P`, un `netstat -tulpn` filtré, et `last -n 20`.

| Commande déclarée | État réel |
| --- | --- |
| `df -P` | binaire présent, sortie stable, aucune alerte |
| `netstat -tulpn` | **le binaire `netstat` n'existe pas dans l'image** |
| `last -n 20` | **le binaire `last` n'existe pas dans l'image** |

Le contrôle est sans appel :

```
$ docker exec single-node-wazuh.manager-1 sh -c "command -v df; command -v last; command -v netstat"
/usr/bin/df
```

Seul `df` répond. Les deux autres sont exécutées dans le vide à chaque passage, depuis l'installation, sans qu'aucune erreur ne remonte.

**Le constat à retenir :** une surveillance qui a l'air branchée est plus dangereuse qu'une surveillance absente, parce que personne ne va la vérifier.

### L'essai mené

Un quatrième bloc a été ajouté sur une commande dont la sortie peut varier, à soixante secondes d'intervalle.

| Étape | Résultat |
| --- | --- |
| Bloc écrit dans le fichier du dépôt | présent, vérifié |
| `docker compose restart` | **sans effet** |
| `wazuh-control restart` | **sans effet**, le fichier est réinitialisé |
| `--force-recreate` | **bloc chargé**, ligne de journal à l'appui |
| Changement provoqué dans `/tmp` | **aucune alerte, aucune archive** |

La ligne qui vaut preuve de chargement :

```
2026/12/10 01:52:35 wazuh-logcollector: INFO: Monitoring output of command(60): find /tmp -name 'wazuh-tp-*' | wc -l
```

**Ce que l'essai démontre, et ce qu'il ne démontre pas.** Le module est déclaré, chargé et planifié. Mais un changement de sortie ne produit par défaut **ni alerte ni archive** : l'événement est classé à un niveau qui ne remonte pas, et l'archivage complet n'est pas activé. Pour obtenir une alerte, il faut une règle qui lui donne un niveau.

**Conclusion honnête :** le module détecte, mais il ne réveille personne sans règle ni archivage.

### Le piège d'exploitation, payé en direct

| Commande | Effet sur la configuration |
| --- | --- |
| `docker compose restart` | relance les services sur la **copie** faite à la création |
| `wazuh-control restart` | réinitialise le fichier depuis la source |
| `docker compose up -d --force-recreate` | **relit la source**, seule méthode effective |

Modifier la configuration à l'intérieur du conteneur ne sert à rien : elle est réécrite. Il faut modifier le fichier du dépôt, puis **recréer** le conteneur. C'est l'écart entre « ce que j'ai écrit » et « ce qui est appliqué », celui qui fait échouer une mise en production.

**Pour Santélia**, l'usage visé est d'être prévenu si un nouveau port s'ouvre sur un serveur.

## 18. Conformité réglementaire

Chaque règle porte des étiquettes de conformité, et le tableau de bord a un module par référentiel. Rien à configurer, l'information est déjà dans les alertes.

| Référentiel | Ce qu'il couvre |
| --- | --- |
| RGPD | données personnelles, et ici des données de santé |
| PCI DSS | données de carte bancaire |
| NIST 800-53 | référentiel américain de sécurité |
| TSC | critères de confiance |
| HIPAA | données de santé, cadre américain |

L'audit de configuration du thème 2 produit la même matière par un autre chemin : un contrôle CIS satisfait est une preuve, et son étiquette réglementaire la rend opposable.

**Pour Santélia**, le sujet dépasse le RGPD : l'hébergement de données de santé en France relève de la certification **HDS**. C'est un argument à connaître, même s'il sort du périmètre technique du projet.

## 19. Cloud et conteneurs

Des modules du serveur ou de l'agent lisent les journaux des services en ligne par leur interface de programmation : AWS, Azure, Google Cloud, Microsoft 365, GitHub, Docker.

**Preuve disponible : aucune.** Il n'y a pas de compte cloud dans ce lab. Le module se présente comme une capacité disponible, hors du périmètre du projet, le cahier des charges excluant toute migration cloud.

**Pour Santélia**, l'usage serait de surveiller Microsoft 365 si la messagerie y est hébergée.

## 20. Intégrations et notifications

Le serveur appelle un outil externe pour les alertes au-dessus d'un niveau choisi : courriel, Slack, PagerDuty, VirusTotal, ou un outil d'automatisation de la réponse. L'interface de programmation permet aussi de piloter Wazuh par script.

**Preuve disponible : aucune, et c'est un écart assumé. Aucune notification n'est configurée : l'alerte s'arrête à l'écran.**

**Pourquoi c'est le module le plus important des six.** La chaîne complète est : détecter, puis **alerter un humain**, puis agir. Ce lab va jusqu'à l'action pour la réponse active, mais le maillon de la notification manque. Un outil de détection qui n'avertit personne ne réduit pas la panne, il produit un journal que quelqu'un lira après coup.

**Pour Santélia**, l'usage serait un courriel à l'astreinte pour toute alerte de niveau 12 ou plus.

## 21. Gestion centralisée des agents

Les agents sont rangés dans des groupes — serveurs web, hyperviseurs — et chaque groupe reçoit un fichier de configuration commun, poussé par le serveur.

<figure>
  <img src="figures/fig-37-partie-b-agent-actif.png" alt="Fiche de l'agent 001, actif, avec son inventaire système">
  <figcaption>L'agent 001 sur le nœud principal : actif, inventaire remonté seul, et date d'enregistrement au 10 décembre à 02:26:03.</figcaption>
</figure>

| Élément | Relevé |
| --- | --- |
| Agent | **001**, sur le nœud principal |
| État | **active** |
| Système | Debian GNU/Linux 12, Wazuh v4.14.0 |
| Inventaire | 2 cœurs, 5,8 Go, Intel i5-8500, nom d'hôte `pve-a` |
| Enregistrement | **10 décembre 2026 à 02:26:03** |

**Ce que la fiche affiche, et ce qu'elle n'affiche pas.** L'interface montre **192.168.1.151**, la dernière adresse connue de l'agent, et non la restriction d'enrôlement. Celle-ci se lit sur le serveur, et vaut `any` :

```
$ docker exec single-node-wazuh.manager-1 /var/ossec/bin/agent_control -l

  ID: 000, Name: wazuh.manager (server), IP: 127.0.0.1, Active/Local
  ID: 001, Name: pve-a, IP: any, Active
```

**Le point de vigilance.** L'enrôlement n'est pas authentifié : un agent peut se déclarer depuis n'importe quelle machine du réseau, et un attaquant pourrait injecter de faux journaux pour masquer son activité.

**Le comportement après reconstruction.** La pile a été arrêtée, les conteneurs supprimés puis recréés. L'agent est revenu actif de lui-même, mais la date d'enregistrement prouve qu'il s'est **réenrôlé** le 10 décembre à 02:26. La formulation juste est donc : **l'agent se réenrôle seul quand le serveur perd son registre**, sans intervention sur la machine. C'est une propriété d'exploitation réelle, qui évite de repasser sur chaque serveur après une reconstruction.

**Pour Santélia**, une configuration pour les trois nœuds Proxmox, une autre pour les machines applicatives, sans visite.

## 22. Couverture des six modules

| Module | Ce qu'il apporte | Preuve |
| --- | --- | --- |
| Rootkits | Recherche de compromission, 23 s par scan | **Relevé** : huit contrôles, 43 200 s |
| Commandes | N'importe quelle commande devient un signal | **Relevé** : trois blocs dont deux morts |
| Conformité | Des preuves opposables par référentiel | **Capture** : étiquettes RGPD, NIST, PCI DSS |
| Cloud | Capacité hors périmètre | **Aucune**, annoncé comme tel |
| Intégrations | Sortir l'alerte de l'écran | **Aucune**, écart identifié |
| Agents | Enrôlement, inventaire, réenrôlement automatique | **Capture** : agent 001 |

## 23. Les trois constats de terrain

Aucun ne figure dans une documentation officielle.

**1. Deux blocs de surveillance sur trois exécutent une commande absente de l'image.** Le serveur les déclare, les planifie, et n'obtient jamais rien.

**2. Modifier la configuration du conteneur ne sert à rien.** Le fichier est réécrit à chaque démarrage des services. Seule la recréation fait relire le fichier du dépôt.

**3. Un changement de sortie de commande ne produit ni alerte ni archive.** Le module détecte, mais ne notifie pas, et ne laisse aucune trace.

---

## 24. Les six réponses aux questions croisées

**DÉTECTER — 1. Différence entre règle simple, enfant et corrélation ?**
La simple reconnaît un type de ligne sans rien hériter, par exemple la 5710 sur un « Invalid user ». L'enfant hérite d'une règle parente par `<if_sid>` et ajoute une condition : la 100100 hérite de la 5710 et ne se déclenche que sur un compte d'administration inexistant. La corrélation ne regarde pas une ligne mais une répétition : la 100101 compte quatre 100100 en soixante secondes, avec `frequency`, `timeframe` et `<same_srcip />`. Reconnaître, préciser, compter.

**DÉTECTER — 2. À quoi sert `wazuh-logtest`, et pourquoi avant de redémarrer ?**
Il rejoue une ligne de journal dans le moteur de règles et affiche les trois phases : décodage, prétraitement, correspondance. On l'utilise avant de redémarrer parce qu'une règle mal formée dans `local_rules.xml` peut empêcher le serveur de démarrer, ou pire, rester sans effet sans le signaler. Il valide sans interrompre le service ni lancer la moindre attaque.

**DÉTECTER — 3. Que signifie T1110 dans MITRE ATT&CK ?**
**Brute Force**, rattachée à la tactique **Credential Access**. Le catalogue y range les essais systématiques d'identifiants : devinette de mot de passe, cassage hors ligne, pulvérisation sur plusieurs comptes, réutilisation d'identifiants fuités. Dans ce lab, la force brute du 3 décembre a produit 21 échecs et 18 occurrences de Credential Access.

**CONTRÔLER — 1. Qu'est-ce qu'un benchmark CIS, et que mesure le score SCA ?**
Un guide de durcissement public et versionné pour un système donné, ici le CIS Debian Linux 12 v1.1.0 : une liste de contrôles vérifiables, chacun avec sa justification et sa remédiation. Le score est le pourcentage de contrôles satisfaits parmi ceux réellement applicables : 74 satisfaits, 111 échoués, 22 sans objet, soit 40 % calculés sur 185 contrôles et non sur les 207 du référentiel.

**CONTRÔLER — 2. Pourquoi ne pas appliquer toutes les recommandations SCA sur un nœud Proxmox ?**
Parce qu'un nœud d'hyperviseur n'est pas un serveur applicatif, et que certains contrôles cassent le cluster. Désactiver la connexion root en SSH coupe les échanges entre nœuds et fait perdre le quorum. Activer un pare-feu local filtre aussi le trafic interne du cluster. Séparer `/tmp` ou `/home` n'a aucun sens sur un hyperviseur. Le référentiel ignore le rôle de la machine, c'est à l'auditeur de trier.

**CONTRÔLER — 3. Pourquoi Wazuh et OpenVAS ne trouvent-ils pas les mêmes vulnérabilités ?**
Ils ne regardent pas du même endroit. OpenVAS observe la machine depuis le réseau, sans authentification, comme un attaquant : services exposés, bannières, protocoles faibles. Wazuh lit l'inventaire des paquets depuis l'intérieur et le croise avec une base de CVE : il voit les failles des logiciels installés, exposés ou non. La preuve est dans ce lab : OpenVAS a relevé un algorithme MAC faible en SSH, que Wazuh ne voit pas ; Wazuh a relevé 75 CVE sur les paquets, dont 3 critiques, qu'OpenVAS n'a pas remontées.

---

## 25. Points de vigilance

| # | Constat | Conséquence | Mesure appliquée |
| --- | --- | --- | --- |
| 1 | **Deux règles de déclenchement produisent deux réponses actives concurrentes** | la seconde annule la première, et le blocage n'a pas lieu | **une seule règle de corrélation par réponse active** |
| 2 | La règle 651 prouve que le binaire a été appelé, pas que le blocage a eu lieu | un blocage annoncé mais inexistant donne un faux sentiment de protection | contrôle systématique sur la machine avec `iptables -S` |
| 3 | Le retrait du blocage est une commande envoyée par le serveur | si le serveur tombe après la pose, le blocage reste indéfiniment | contrôle manuel du pare-feu après chaque essai |
| 4 | Un blocage automatique ne distingue pas un attaquant d'un utilisateur légitime | une fausse alerte coupe un accès en production | délai court, blocage limité à une adresse |
| 5 | L'agent exécute la commande sous le compte root | un ordre détourné agit avec les droits de l'agent | filtrer l'accès au port de l'agent, et le chiffrer |
| 6 | **L'agent accepte un enrôlement depuis n'importe quelle adresse** | un attaquant peut injecter de faux journaux | filtrage et chiffrement du port d'enrôlement |
| 7 | **L'indexeur est publié sur toutes les interfaces par la composition officielle** | l'historique complet des journaux est exposé au réseau | publication ramenée à la boucle locale |
| 8 | **Deux blocs de surveillance de commandes appellent un binaire absent** | déclarés, planifiés, et jamais exécutés | contrôle de l'existence du binaire avant déclaration |
| 9 | **Modifier la configuration dans le conteneur ne sert à rien** | le fichier est réécrit à chaque démarrage | modifier le fichier du dépôt, puis recréer |
| 10 | Aucune notification n'est configurée | l'alerte s'arrête à l'écran | module des intégrations à mettre en œuvre |

**Le n° 1 a coûté le plus cher, et il n'est dans aucune documentation.** Avec `rules_id` réglé sur trois identifiants dont une règle à déclenchement multiple, l'attaque a produit deux alertes simultanées. Le journal de réponse active montre alors deux `add` suivis de deux `abort` : le gestionnaire a annulé les deux exécutions, et le pare-feu est resté vide. Pendant ce temps, la console affichait « Host Blocked ».

Réduire la cible à une seule règle de corrélation a suffi : une alerte, un déclenchement, une règle de pare-feu posée.

**Le n° 2 en découle.** Un tableau de bord n'est pas une preuve d'effet. Il rapporte ce que le binaire a dit, pas ce que le système a fait.

**Le n° 4 est le plus délicat à assumer.** Une réponse automatique est une décision prise sans humain : elle peut se tromper. Le délai court et le blocage d'une seule adresse sont ce qui rend l'erreur réversible.

---

## 26. Ce que cette brique apporte au dossier

| Apport | Détail |
| --- | --- |
| Une chaîne complète | détecter, contrôler l'état de la machine, puis agir sans humain |
| Une détection qui va jusqu'à l'action | l'alerte produit un effet mesurable et réversible |
| La preuve du retour à la normale | le blocage est levé seul, et le contrôle le confirme |
| Une couverture réglementaire affichée | RGPD, NIST 800-53, PCI DSS dans les alertes |
| Un lien direct avec la gestion d'incident | la réponse active est le premier acte réflexe d'une procédure |
| Trois constats introuvables ailleurs | binaire absent, configuration écrasée, événement non archivé |

**Le lien avec Santélia est immédiat.** Le client a connu six heures de blocage. Une attaque par force brute sur un serveur de clinique serait ici détectée en deux secondes et bloquée en quatre, sans attendre qu'un technicien prenne la main. Et le retour automatique évite qu'une mesure de protection ne devienne elle-même une panne.

---

## 27. Reproduire l'essai

Le protocole tient en cinq minutes, sur une machine surveillée par un agent Wazuh. Les adresses sont celles de ce lab, à adapter.

**1. Créer le dossier et son fichier témoin**

```bash
mkdir -p /srv/santelia/dossiers
echo "acces_admin=192.168.1.1" > /srv/santelia/dossiers/config_acces.txt
```

**2. Déclarer la surveillance**

Dans `/var/ossec/etc/ossec.conf`, à l'intérieur du bloc `<syscheck>` :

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

Dans le tableau de bord, module Threat Hunting, filtre `rule.id:550`. **Attendu :** la règle 550, avec le contenu avant et après grâce à `report_changes`.

**Si rien n'apparaît**, trois vérifications dans cet ordre : la plage de temps affichée dans l'interface, puis le journal de l'agent avec `grep dossiers /var/ossec/logs/ossec.log`, puis la présence de la ligne dans `ossec.conf`.

**Pour aller jusqu'au blocage**, il faut configurer la réponse active sur le serveur puis attaquer depuis une station dédiée. Attention : un blocage mal maîtrisé coupe un accès. Dans le doute, la règle se retire à la main avec `iptables -D INPUT -s <adresse> -j DROP`.

---

## 28. Trois questions fréquentes

**Quelle différence entre surveillance périodique et temps réel ?**
Le mode périodique refait un scan complet toutes les douze heures : une modification peut rester invisible tout ce temps. Le temps réel s'appuie sur le noyau, qui prévient l'agent au moment du changement, et l'alerte part en quelques secondes.

**Comment fonctionne la réponse active, et à quoi sert le délai ?**
Le serveur reçoit l'alerte, décide, et envoie un ordre à l'agent de la machine attaquée. L'agent exécute le binaire, qui ajoute une règle de pare-feu. Le délai évite un blocage définitif : à l'expiration, le serveur renvoie une seconde commande avec le paramètre `delete`.

**Quel est le risque, et comment le limiter ?**
Le blocage peut viser un utilisateur légitime ou une machine d'administration, ce qui coupe un accès en production. On le limite par un délai court, un blocage portant sur une seule adresse, et un contrôle systématique du pare-feu. Et on ne déclenche jamais l'action depuis la machine qui sert à administrer.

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

### A.6 Conformité et vulnérabilités

```
Référentiel : Center for Internet Security Debian Linux 12 Benchmark v1.1.0
Réussies    : 74
Échouées    : 111
Sans objet  : 22
Score       : 40 %

Vulnérabilités : 3 critiques · 20 élevées · 44 moyennes · 8 faibles
Paquets les plus exposés : libxml2 (14) · gnutls-bin (4) · libgnutls30 (4)
```

### A.7 Modules complémentaires

```
rootcheck : disabled no · frequency 43200 · 8 contrôles sur 8
            scan 01:25:23 → 01:25:46 · 0 alerte

commandes : df -P (présent) · netstat (absent) · last (absent)
            bloc ajouté chargé : command(60) find /tmp
            changement provoqué : 0 alerte, 0 archive

agents    : ID 001 · pve-a · IP any · Active
            enregistrement 10/12/2026 02:26:03
```

---

*Documentation technique — brique 03, trois thèmes et modules complémentaires.*
