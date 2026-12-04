# Santélia — Supervision : hôte raccordé et alerte chronométrée

> Brique 03 — Zabbix. Un hôte réel, des métriques collectées, une alerte mesurée au bout de cinq secondes.
> 04/12/2026

---

## 1. Objet

La plateforme de supervision était déployée mais ne surveillait rien. Ce document couvre le raccordement d'un premier hôte, la mesure de ce que le modèle de supervision remonte réellement, et le chronométrage d'une alerte provoquée.

Il répond à l'exigence de recette de la brique 03 : **vérifier la remontée et déclencher une alerte**.

---

## 2. L'hôte choisi

<figure>
  <img src="figures/fig-24-zbx-hote-raccorde.png" alt="Liste des hôtes Zabbix avec l'hôte raccordé en vert">
  <figcaption>L'hôte <code>srv-dpi-santelia</code> raccordé, availability ZBX verte, face à l'hôte interne resté en échec.</figcaption>
</figure>

| Élément | Valeur |
| --- | --- |
| Hôte | `srv-dpi-santelia` |
| Adresse | 192.168.1.160 |
| Interface de collecte | Agent, port 10050 |
| Groupe | `Santélia` |
| Modèle appliqué | `Linux by Zabbix agent` |
| État | Actif, availability **verte** |

**La cible n'est pas choisie au hasard.** C'est la machine critique du scénario Santélia, celle qui porte le plan de reprise et dont la bascule a été mesurée à 2 min 24 s. Superviser cette machine, c'est superviser ce que le dossier promet de rendre disponible.

**Ce que la capture montre aussi.** La ligne `Zabbix server`, juste en dessous, reste en échec : aucun agent n'est installé sur le serveur lui-même. Le superviseur ne surveille pas son propre socle, et cette ligne rouge le signale en permanence.

---

## 3. Ce que le raccordement produit

L'attachement du modèle ne crée pas seulement une ligne dans une liste.

| Élément créé | Nombre | Origine |
| --- | --- | --- |
| Métriques | **69** | modèle, puis règles de découverte |
| Déclencheurs | **26** | modèle, puis déclencheur ajouté |
| Graphiques | **14** | modèle |
| Règles de découverte | **3** | interfaces réseau, systèmes de fichiers |

**Les deux tiers des métriques apparaissent seuls.** Les règles de découverte interrogent la machine, relèvent ses interfaces et ses points de montage, puis créent les métriques correspondantes. Une machine avec quatre interfaces et trois systèmes de fichiers n'a pas besoin de quatre et trois déclarations manuelles.

**L'inventaire remonte également.** Description du système, version du noyau, architecture, nom d'hôte : ces informations sont lues par l'agent, pas saisies par l'administrateur.

---

## 4. La métrique ajoutée

Le modèle fournit des métriques de ressources, pas de disponibilité applicative. Une métrique a donc été ajoutée pour surveiller le service HTTP de la machine.

<figure>
  <img src="figures/fig-25-zbx-item-service-http.png" alt="Formulaire de création de la métrique Service HTTP">
  <figcaption>Métrique <code>net.tcp.service[http,,80]</code>, collectée toutes les dix secondes.</figcaption>
</figure>

| Paramètre | Valeur | Raison |
| --- | --- | --- |
| Clé | `net.tcp.service[http,,80]` | Interroge l'agent, qui tente une connexion sur le port 80 de la machine locale |
| Type d'information | Numérique non signé | La valeur vaut 1 ou 0 |
| Intervalle | **10 s** | Choix de mesure, voir ci-dessous |

**L'intervalle est un choix de recette, pas un réglage par défaut.** La valeur livrée est de soixante secondes. Avec cet intervalle, une panne survenue juste après un relevé n'est signalée qu'une minute plus tard, et le délai mesuré ne dit plus rien de la réactivité du dispositif : il ne mesure que la position de la panne dans le cycle. Dix secondes rendent la mesure interprétable.

**Le contrôle avant enregistrement.** La fenêtre de test interroge la cible à travers le serveur, et non depuis le serveur lui-même.

<figure>
  <img src="figures/fig-26-zbx-test-item.png" alt="Fenêtre de test de la métrique, valeur 1">
  <figcaption>Valeur obtenue : 1. La chaîne serveur, réseau et agent fonctionne de bout en bout.</figcaption>
</figure>

Une seule valeur prouve ici trois choses : la clé est syntaxiquement valide, l'agent répond, et le flux réseau entre le serveur de supervision et la cible est ouvert. C'est le contrôle le plus rentable de toute la configuration.

---

## 5. Le déclencheur

Une métrique collecte une valeur. Elle ne décide rien. Le déclencheur est ce qui transforme une valeur en événement.

<figure>
  <img src="figures/fig-27-zbx-trigger-expression.png" alt="Formulaire du déclencheur Service HTTP indisponible">
  <figcaption>Déclencheur de sévérité haute, sur la valeur nulle de la métrique.</figcaption>
</figure>

| Paramètre | Valeur |
| --- | --- |
| Nom | `Service HTTP indisponible` |
| Sévérité | Haute |
| Expression | `last(/srv-dpi-santelia/net.tcp.service[http,,80])=0` |
| Résolution | Automatique, sur retour à la valeur 1 |

**La résolution est automatique et c'est volontaire.** Un déclencheur qui ne se referme pas oblige à acquitter chaque alerte à la main, et une console pleine d'alertes acquittées ne se lit plus. La valeur remonte toutes les dix secondes : le retour à 1 referme l'événement sans intervention.

---

## 6. La mesure

Le service a été arrêté, puis relancé, en relevant l'heure à chaque commande.

| Instant | Événement |
| --- | --- |
| **18:32:21** | Arrêt du service HTTP sur la cible |
| **18:32:26** | Alerte `PROBLEM` enregistrée par Zabbix |
| **18:33:42** | Relance du service |
| **18:33:46** | Alerte passée en `RESOLVED` |

| Indicateur | Valeur | Ce qu'il mesure |
| --- | --- | --- |
| **Délai de détection** | **5 s** | Entre la panne et l'alerte affichée |
| **Délai de résolution** | **4 s** | Entre le rétablissement et la fermeture de l'alerte |
| **Durée de l'indisponibilité alertée** | **1 min 20 s** | Entre l'ouverture et la fermeture du problème |

<figure>
  <img src="figures/fig-28-zbx-evenement-detail.png" alt="Détail de l'événement avec expression, sévérité et horodatage">
  <figcaption>Détail de l'événement : expression évaluée, valeur opérationnelle nulle, horodatage à la seconde.</figcaption>
</figure>

<figure>
  <img src="figures/fig-29-zbx-probleme-en-cours.png" alt="Écran des problèmes avec l'alerte en cours">
  <figcaption>Problème ouvert, sévérité haute, rattaché à l'hôte et à la métrique.</figcaption>
</figure>

<figure>
  <img src="figures/fig-30-zbx-probleme-resolu.png" alt="Écran des problèmes avec l'alerte résolue">
  <figcaption>Le problème s'est refermé seul après le rétablissement, sans acquittement manuel.</figcaption>
</figure>

**Le délai de cinq secondes s'explique.** L'intervalle de collecte est de dix secondes, la panne est survenue au milieu d'un cycle. Le dispositif n'a pas de latence propre : il voit la panne au relevé suivant. La mesure ne dit donc pas « Zabbix réagit en cinq secondes », elle dit « la détection est bornée par l'intervalle choisi ».

**Ce que la mesure ne prouve pas.** Elle établit que l'alerte est levée et refermée. Elle n'établit pas qu'un humain serait prévenu : aucune action de notification n'est configurée, et l'alerte reste dans la console. C'est l'écart principal de cette brique, et il est traité au point de vigilance n° 1.

**Le décalage horaire a été corrigé avant la mesure.** La cible était en temps universel alors que le serveur de supervision est réglé sur l'heure de Paris. Une alerte horodatée une heure avant la commande qui l'a provoquée rend toute chronologie ininterprétable, en particulier pendant un incident de sécurité. La cible a été alignée avant le relevé.

---

## 7. Points de vigilance

| # | Constat | Conséquence | Mesure appliquée |
| --- | --- | --- | --- |
| 1 | Aucune action de notification configurée | L'alerte n'existe que dans l'interface ; personne n'est prévenu en dehors de la console | Notification à organiser, par messagerie ou courriel |
| 2 | Collecte de l'agent en clair, sans authentification mutuelle | Un agent peut être usurpé ou écouté sur le segment | Chiffrement par clé prépartagée à déployer |
| 3 | Le superviseur ne surveille pas son propre socle | Une panne du serveur de supervision ne produit aucune alerte | Hôte interne désactivé pour ne pas saturer la console ; agent à installer sur le serveur |
| 4 | Intervalle de collecte fixé pour la mesure | Un intervalle court multiplie les relevés et l'historique | Intervalle à arbitrer par criticité de la métrique |
| 5 | Port d'écoute de l'agent ouvert à tout le segment | Surface d'écoute inutilement large | Filtrage réseau à planifier avec le pare-feu |

**N° 1 est le plus sérieux, et il n'est pas technique.** Toute la chaîne fonctionne, du service jusqu'à l'écran, mais elle s'arrête à l'écran. Un dispositif de supervision qui n'avertit personne ne réduit pas la durée d'indisponibilité : il produit un journal que quelqu'un consultera après coup.

**N° 2 rejoint un constat identique sur la détection d'intrusion.** Les deux plateformes de la brique communiquent en clair et acceptent leurs agents sans contrôle d'origine. Deux mécanismes, un seul défaut, une seule mesure à écrire dans la politique de sécurité.

---

## 8. Ce que cette section apporte au dossier

| Apport | Détail |
| --- | --- |
| La preuve de recette de la brique 03 | Une alerte réellement provoquée, horodatée, avec son délai de détection et de résolution |
| Une mesure explicable | Le délai est borné par l'intervalle choisi, et cette relation est démontrée plutôt que supposée |
| Un actif réellement supervisé | La machine critique du scénario, pas un serveur de démonstration |
| La distinction détecter et rétablir | Zabbix détecte en 5 s ; le gestionnaire de disponibilité rétablit en 2 min 24 s. Deux mécanismes, deux échelles |

**La comparaison des deux briques est l'argument le plus fort.** La haute disponibilité rétablit le service en deux minutes vingt-quatre. La supervision signale la panne en cinq secondes. Le service est donc signalé avant d'être rétabli, et l'exploitant dispose de deux minutes pour décider s'il intervient ou s'il laisse le gestionnaire faire son travail. Sans la supervision, ces deux minutes sont du silence.

---

*Documentation technique — brique 03, supervision par métriques.*
