# Santélia — Journal des commandes : sauvegarde

> Brique 02 — séquence complète de mise en œuvre, par environnement d'exécution.
> Mise à jour : 12/10/2026

---

## Préambule — Cinq environnements, cinq périmètres

Les commandes ne s'exécutent pas au même endroit, et les confondre est la principale source
d'erreur sur ce montage.

| Environnement | Rôle |
| --- | --- |
| **Poste de travail** | Mesures, accès client, tunnels |
| **Hôte physique** | Porte le cluster et le serveur de sauvegarde primaire |
| **Cluster** | Héberge les machines applicatives à sauvegarder |
| **Serveur de sauvegarde primaire** | Stocke les sauvegardes |
| **Serveur de sauvegarde secondaire** | Porte la copie, hors du support primaire |

Deux réflexes en découlent. **Un stockage déclaré sur l'hôte n'est pas visible depuis le cluster**, et inversement : c'est ce qui fait échouer la première sauvegarde, point de vigilance n° 3. Et **la commande d'administration du serveur de sauvegarde n'est pas dans le chemin d'un utilisateur ordinaire** : sans élévation, le shell répond qu'elle est introuvable. Toutes les commandes de cette famille se lancent donc avec élévation.

---

## A.1 Récupération de l'image d'installation — sur l'hôte

```
cd /var/lib/vz/template/iso

wget --no-check-certificate https://download.proxmox.com/iso/proxmox-backup-server_4.2-1.iso

sha256sum proxmox-backup-server_4.2-1.iso
```

**Contrôle :** comparer l'empreinte obtenue à celle publiée par l'éditeur. La vérification du
certificat ayant dû être désactivée, ce contrôle devient obligatoire.

---

## A.2 Création de la machine — sur l'hôte

```
qm create 320 \
  --name pbs01 \
  --ostype l26 \
  --memory 2048 --balloon 0 \
  --sockets 1 --cores 2 --cpu host \
  --scsihw virtio-scsi-single \
  --scsi0 local-lvm:20,discard=on,iothread=1 \
  --ide2 local:iso/proxmox-backup-server_4.2-1.iso,media=cdrom \
  --boot 'order=scsi0;ide2' \
  --net0 virtio,bridge=vmbr0 \
  --agent enabled=1 \
  --onboot 1
```

**Ajout du disque de données**, après l'installation :

```
qm set 320 --scsi1 local-lvm:40,discard=on,iothread=1
qm config 320 | grep scsi
```

**Contrôle de l'adresse réseau** avant installation :

```
ping -c2 <adresse-cible>
```

L'absence de réponse au format « destination injoignable » confirme que l'adresse est libre.

---

## A.3 Protection du stockage — sur l'hôte

**Constat initial :**

```
grep -rn "thin_pool_autoextend" /etc/lvm/

lvmconfig --type current activation/thin_pool_autoextend_threshold
lvmconfig --type default activation/thin_pool_autoextend_threshold
lvmconfig --type default activation/thin_pool_autoextend_percent
```

Au moment du relevé initial, aucune valeur n'était définie dans la configuration courante : le
seuil effectif était de 100 %, l'extension automatique ne se déclenchait jamais.

**État actuel de l'hôte :** seuil fixé à **80 %**, extension de **10 %**. Le contrôle se fait par
`lvmconfig --type current`.

**Correction appliquée :**

```
grep -n "^activation {" /etc/lvm/lvm.conf
nano +<numero> /etc/lvm/lvm.conf
```

Section `activation`, ajouter le seuil et le pourcentage calibré.

**Application et contrôle :**

```
systemctl restart lvm2-monitor
pgrep -a dmeventd
lvmconfig --type current activation/thin_pool_autoextend_threshold

lvs <pool> -o lv_name,lv_size,data_percent,metadata_percent
vgs
```

Le démon de surveillance n'est **pas** déclaré comme service indépendant sur cette version : son
contrôle s'effectue par recherche de processus.

---

## A.4 Accès à l'interface par tunnel SSH — sur le poste de travail

**Configuration retenue :**

```
Host <alias-hote>
    HostName <hote-physique>
    User root
    IdentityFile ~/.ssh/id_ed25519
    LocalForward 8007 <adresse-pbs>:8007
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h
    ControlPersist 12h
```

**Contrôles :**

```
ssh -G <alias-hote> | grep -E "^(hostname|user|localforward|control)"

ssh -Nf <alias-hote>
ssh -O check <alias-hote>
ss -tlnp | grep 8007
```

L'écoute doit se faire **exclusivement sur l'adresse de bouclage**, ce qui confirme que le port
de l'interface d'administration n'est jamais exposé sur le réseau.

---

## A.5 Entrepôt de données — sur le serveur de sauvegarde

```
proxmox-backup-manager datastore list
proxmox-backup-manager cert info | grep -i fingerprint
```

**Relevé de l'empreinte du certificat** — elle servira à authentifier le serveur lors du
raccordement.

**Préparation du stockage**, depuis l'interface : onglet `Stockage et disques`, puis création
d'un répertoire sur le disque de données.

**Contrôle :**

```
df -h | grep datastore
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
```

Le répertoire est référencé **par identifiant unique** et non par nom de disque, ce qui rend le
montage stable dans le temps.

---

## A.6 Compte de service — sur le serveur de sauvegarde

```
proxmox-backup-manager user list
proxmox-backup-manager acl list
```

Le compte doit apparaître au format `<utilisateur>@<royaume>`, sans doublon de royaume. Les
permissions portent sur le seul entrepôt concerné, avec un rôle d'écriture et un rôle de lecture.
Le principe appliqué est le moindre privilège.

---

## A.7 Raccordement du cluster — sur un nœud du cluster

```
pvesm status
pvesm list <stockage-pbs>
```

L'état « actif » du stockage valide simultanément quatre éléments : connectivité réseau,
authentification du compte, adéquation des permissions et conformité de l'empreinte du certificat.

---

## A.8 Sauvegarde

```
vzdump <vmid> --storage <stockage-pbs> --mode snapshot --compress zstd
```

Le mode instantané sauvegarde sans interrompre le service. Le journal doit mentionner l'appel à
l'**agent invité** pour geler puis libérer le système de fichiers : c'est ce qui garantit une
sauvegarde cohérente applicative.

```
pvesm list <stockage-pbs>
```

**Relevés d'exécution :** reportés en **annexe A.1, A.2 et A.4 du document de synthèse**.

---

## A.9 Restauration

**Vers un identifiant de machine distinct**, afin de préserver l'originale :

```
qmrestore <stockage-pbs>:backup/vm/<vmid>/<horodatage> <vmid-cible> --storage <stockage-zfs>
```

**Contrôles après restauration :**

```
qm config <vmid-cible>
qm list
```

**Test fonctionnel :**

```
qm agent <vmid-cible> network-get-interfaces
ping -c2 <adresse-cible>
curl -s http://<adresse-cible>/<chemin-temoin>
```

**Attention :** la copie restaurée reprend l'identité réseau de l'originale, adresse matérielle
comprise. Le contrôle des interfaces le confirme. Toute mise en service simultanée exige une
renumérotation.

**Arrêt d'une ressource gérée en haute disponibilité :** la commande d'arrêt directe est
arbitrée par le gestionnaire, qui relance la machine. L'arrêt effectif passe par le gestionnaire.

**Relevés d'exécution :** le journal complet de restauration, avec son débit et sa durée, est
reporté en **annexe A.3 du document de synthèse**.

---

## A.10 Installation du serveur de sauvegarde secondaire — sur une machine physique distincte

Le second serveur est le point qui rend la stratégie 3-2-1 réelle. Tant qu'il n'existe qu'un seul
serveur de sauvegarde, et qu'il vit sur la machine qu'il protège, la sauvegarde disparaît avec la
donnée.

**Installation en paquet natif**, sans hyperviseur : la machine est dédiée, elle n'a pas à
héberger d'autres charges.

```
apt update
apt install proxmox-backup-server
```

**Choix demandé pendant l'installation.** L'agent de messagerie intégré demande son type de
configuration. Retenir « **système local uniquement** ».

| Élément | Valeur retenue |
| --- | --- |
| Type de configuration de messagerie | Système local uniquement |
| Nom de messagerie système | `<nom-complet-de-la-machine>.local` |

Le serveur n'émet aucun courrier vers l'extérieur : il n'en produit que pour ses propres notifications. Une configuration ouverte au réseau ferait échouer chaque remise et remplirait le journal d'erreurs sans bénéfice.

**Contrôles après installation :**

```
systemctl status proxmox-backup-proxy --no-pager | head -5
ss -tlnp | grep 8007
ip -br addr
```

| Contrôle | Valeur attendue | Objet |
| --- | --- | --- |
| Service | actif | L'interface répond |
| Port **8007** | en écoute | L'interface est joignable |
| Adresse principale | **inchangée** | La configuration réseau n'a pas été altérée |

**Le troisième contrôle est le plus important des trois.** L'installation installe un nouveau jeu
d'outils réseau, susceptible de reprendre la gestion des interfaces et de casser la configuration
existante. C'est le risque d'une installation qui reprend la gestion des interfaces réseau. L'adresse
inchangée confirme que la protection appliquée a tenu, et que la machine reste joignable.

---


<figure>
  <img src="figures/fig-12-pbs02-tableau-de-bord.png" alt="Tableau de bord du serveur secondaire" />
  <figcaption>Le serveur secondaire, sur une machine physique distincte. C'est la vue qui atteste que la troisième copie ne vit pas sur le même hôte que les deux premières.</figcaption>
</figure>

## A.11 Entrepôt de la copie — sur le serveur secondaire

L'entrepôt de la copie est posé dans un sous-répertoire, jamais à la racine : il cohabite sur le
même volume avec un dépôt de sauvegarde de fichiers déjà en exploitation, et les deux ne doivent
pas se mélanger.

**Préparation du répertoire :**

```
id backup
sudo mkdir -p /mnt/backup/pbs-datastore
sudo chown backup:backup /mnt/backup/pbs-datastore
sudo chmod 0750 /mnt/backup/pbs-datastore
ls -ld /mnt/backup/pbs-datastore
```

Relevé :

```
drwxr-x--- 2 backup backup 4096  /mnt/backup/pbs-datastore
```

**Lecture :** le propriétaire est le compte de service créé par l'installation, et les droits sont
restreints au propriétaire. Ces deux points sont **obligatoires** : un entrepôt qui n'appartient
pas au compte de service est refusé à la création.

**Création de l'entrepôt :**

```
sudo proxmox-backup-manager datastore create <entrepot-copie> /mnt/backup/pbs-datastore
sudo proxmox-backup-manager datastore list
```

Relevé :

```
TASK OK
│ santelia-copie │ /mnt/backup/pbs-datastore │
```

La création affiche une progression d'amorçage de la structure de blocs, puis se termine par
`TASK OK`. L'entrepôt est dédupliqué par blocs, comme celui du serveur primaire.

---


<figure>
  <img src="figures/fig-13-pbs02-entrepot-copie.png" alt="Contenu de l'entrepôt de la copie" />
  <figcaption>Le contenu de l'entrepôt de la copie&nbsp;: l'archive reçue du serveur primaire, distincte de son entrepôt d'origine.</figcaption>
</figure>

## A.12 Comptes de service de la synchronisation — deux comptes, deux rôles

La copie mobilise **deux comptes distincts**, un par serveur, et aucun des deux ne dispose d'un
droit d'administration.

**Sur le serveur secondaire — droit d'écriture sur l'entrepôt copié :**

```
sudo proxmox-backup-manager user create <compte-sync>@pbs --password '<mot-de-passe>'
sudo proxmox-backup-manager acl update /datastore/<entrepot-copie> DatastoreBackup --auth-id <compte-sync>@pbs
sudo proxmox-backup-manager user list
sudo proxmox-backup-manager acl list
```

Relevés :

```
│ pbs-sync@pbs │      1 │  never │
```

```
│ pbs-sync@pbs │ /datastore/santelia-copie │         1 │ DatastoreBackup │
```

**Sur le serveur primaire — droit de lecture seule sur l'entrepôt source :**

```
proxmox-backup-manager user create <compte-lecture>@pbs --password '<mot-de-passe>'
proxmox-backup-manager acl update /datastore/<entrepot-primaire> DatastoreReader --auth-id <compte-lecture>@pbs
proxmox-backup-manager user list
proxmox-backup-manager acl list
```

Relevés :

```
│ pbs-reader@pbs │ /datastore/datastore-santelia │         1 │ DatastoreReader │
│ pve-backup@pbs │ /datastore/datastore-santelia │         1 │ DatastoreBackup │
│ pve-backup@pbs │ /datastore/datastore-santelia │         1 │ DatastoreReader │
```

**Lecture du partage des rôles :**

| Compte | Serveur | Rôle | Usage |
| --- | --- | --- | --- |
| `pve-backup@pbs` | Primaire | écriture et lecture | Le cluster qui dépose ses sauvegardes |
| `pbs-reader@pbs` | Primaire | **lecture seule** | Le serveur secondaire qui tire la copie |
| `pbs-sync@pbs` | Secondaire | écriture | Le compte local d'écriture de la copie |

Le compte de lecture ne porte **aucun** rôle d'écriture. C'est le moindre privilège appliqué : la
synchronisation est une opération de lecture par nature, elle n'a aucune raison de pouvoir écrire
chez la source.

**Contrôle de forme :** l'identifiant apparaît au format `<utilisateur>@<royaume>`, avec un seul
royaume. Un royaume en double rend le compte inutilisable, erreur relevée au point de vigilance
n° 2 du document de synthèse.

---

## A.13 Empreinte du certificat et déclaration du dépôt distant

**Relevé de l'empreinte, sur le serveur primaire :**

```
proxmox-backup-manager cert info | grep -i fingerprint
```

```
Fingerprint (sha256): 78:05:ce:aa:b3:32:56:40:9b:27:8c:0f:12:78:cd:2f:e9:1a:39:71:96:d2:
                     10:04:dd:f3:00:ac:e2:d4:0f:26
```

**Déclaration du dépôt distant, sur le serveur secondaire :**

```
sudo proxmox-backup-manager remote create <nom-remote> \
  --host <adresse-primaire> \
  --auth-id <compte-lecture>@pbs \
  --password '<mot-de-passe>' \
  --fingerprint <empreinte-sha256>
```

**Contrôle :**

```
sudo proxmox-backup-manager remote list
sudo proxmox-backup-manager remote show <nom-remote>
```

Relevé :

```
│ name        │ pbs01
│ auth-id     │ pbs-reader@pbs
│ host        │ 192.168.1.161
│ fingerprint │ 78:05:ce:aa:b3:32:56:40:9b:27:8c:0f:12:78:cd:2f:e9:1a:39:71:96:d2:10:04:…
```

**Point de méthode.** L'empreinte se passe **sans guillemets** : elle ne contient que des
deux-points et des caractères hexadécimaux, rien que le shell puisse interpréter. Le mot de passe,
à l'inverse, se passe **entre guillemets simples** : sans eux, les caractères spéciaux qu'il
contient sont interprétés par le shell et la commande part en arrière-plan.

**Pourquoi cette empreinte compte.** Sans elle, le serveur secondaire accepterait le certificat
que lui présenterait n'importe quel serveur répondant à cette adresse. Une interception réseau
suffirait à rediriger la copie vers un serveur tiers, qui l'accepterait sans rien signaler.
C'est le point de contrôle de confiance décrit au point de vigilance n° 1 du document de synthèse.

---

## A.14 Tâche de synchronisation — sur le serveur secondaire

**Création de la tâche :**

```
sudo proxmox-backup-manager sync-job create <nom-tache> \
  --remote <nom-remote> \
  --remote-store <entrepot-primaire> \
  --store <entrepot-copie> \
  --schedule '02,08,14,20:30'

sudo proxmox-backup-manager sync-job list
sudo proxmox-backup-manager sync-job show <nom-tache>
```

Relevé :

```
│ id           │ copie-depuis-pbs01
│ owner        │ root@pam
│ remote-store │ datastore-santelia
│ store        │ santelia-copie
│ remote       │ pbs01
│ schedule     │ 02,08,14,20:30
```

**Propriétaire de la tâche.** Le champ se fixe à la création et se modifie ensuite :

```
sudo proxmox-backup-manager sync-job update <nom-tache> --owner root@pam
```

Il doit correspondre au propriétaire des **groupes de sauvegarde**, c'est-à-dire au compte qui a
produit les archives. Un groupe appartient au compte qui l'a écrit, et une synchronisation n'accepte
de copier que les groupes de son propre propriétaire. Rattacher la tâche à un autre compte produit
un refus explicite au moment de la copie :

```
[vm/100]: sync group vm/100 failed - owner check failed (pbs-sync@pbs != root@pam)
```

Restreindre la tâche au compte de service supposerait donc de transférer la propriété de chaque
groupe, y compris ceux des machines à venir. Le compte dédié reste en place comme cible d'une
restriction ultérieure.

**Le sens de la copie.** La tâche est **tirée** par le serveur secondaire, elle n'est pas poussée
par le primaire. Le serveur primaire n'a donc aucune connaissance de la copie, et aucun droit sur
elle : un compte en lecture seule lui suffit. C'est ce qui rend la copie robuste, et c'est ce que
la colonne de direction vide confirme.

**Exécution manuelle, pour la recette :**

```
sudo proxmox-backup-manager sync-job run <nom-tache>
```

**Relevés d'exécution :** les deux passes de synchronisation, leurs débits et leur tableau de
synthèse sont reportés en **annexe A.5 et A.6 du document de synthèse**.
La présente section ne conserve que la mise en place de la tâche et ses contrôles.

---


<figure>
  <img src="figures/fig-14-pbs02-taches-synchro.png" alt="Tâche de synchronisation" />
  <figcaption>La tâche de synchronisation. Elle est tirée par le serveur secondaire, qui ne détient aucun droit d'écriture sur le serveur primaire.</figcaption>
</figure>

## A.15 Sauvegarde planifiée — sur un nœud du cluster

La sauvegarde a été lancée manuellement pour la recette. Elle doit ensuite être planifiée, sans
quoi elle ne se reproduit jamais, et la copie secondaire ne copie qu'une archive figée.

**Création de la tâche planifiée :**

```
pvesh create /cluster/backup \
  --storage <stockage-pbs> \
  --vmid <vmid> \
  --schedule "02,14:00" \
  --mode snapshot \
  --compress zstd \
  --prune-backups "keep-daily=14,keep-weekly=4,keep-monthly=3" \
  --comment "<libelle>"
```

**Contrôles :**

```
cat /etc/pve/jobs.cfg
pvesh get /cluster/backup
```

Relevé :

```
vzdump: <identifiant-de-tache>
       comment Sauvegarde deux fois par jour de la machine critique
       schedule 02,14:00
       compress zstd
       enabled 1
       mode snapshot
       prune-backups keep-daily=14,keep-monthly=3,keep-weekly=4
       storage pbs-santelia
       vmid 100
```

| Paramètre | Valeur | Objet |
| --- | --- | --- |
| `schedule` | `02,14:00` | Deux exécutions par jour, 02 h et 14 h |
| `mode` | `snapshot` | Sauvegarde sans interruption de service |
| `compress` | `zstd` | Compression avant transfert |
| `prune-backups` | 14 quotidiennes, 4 hebdomadaires, 3 mensuelles | Profondeur d'historique conservée |
| `enabled` | `1` | La tâche est active |

**Exécution manuelle de contrôle :**

```
vzdump <vmid> --storage <stockage-pbs> --mode snapshot --compress zstd
```

**Relevés d'exécution :** journal de sauvegarde, points de restauration présents et occupation
de l'entrepôt copié sont reportés en **annexe A.1, A.2, A.4 et A.7 du document de synthèse**.
La présente section ne conserve que la planification de la tâche et ses contrôles.

---

## A.16 Deux pertes, deux cibles

| Mécanisme | Rythme | Ce qu'il apporte | Perte maximale |
| --- | --- | --- | --- |
| Réplication des volumes | 15 min | Disponibilité. Ne protège pas d'une erreur logique | **15 min** |
| Sauvegarde sur le serveur primaire | Deux fois par jour | Point de restauration exploitable | **12 h** |
| Synchronisation de la copie | Quatre passes par jour | Propagation de l'archive la plus récente | **+30 min** |

**Perte de disponibilité : 15 min.** Un nœud tombe, la machine redémarre ailleurs sur un volume répliqué au plus vieux de 15 minutes.

**Perte de récupération : 12 h 30 au pire.** Une suppression ou un chiffrement ne se corrige pas par la réplication, qui transporte l'erreur. Il faut restaurer, donc revenir à la dernière archive produite par la sauvegarde biquotidienne, plus le délai de propagation.

**Le maillon le plus lent commande.** La synchronisation peut être à jour et ne contenir qu'une archive de la veille. Sa fréquence mesure la fiabilité de la copie, pas la fraîcheur de la donnée.

---

*Documentation publiée depuis le dépôt du projet — version du 12/10/2026.*
