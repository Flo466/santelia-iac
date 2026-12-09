# Santélia — Continuité et reprise : ce que valent les chiffres

> RTO, RPO, RTA, MTPD. Deux registres, deux pertes, et ce qui n'est pas calculable.
> 8 décembre 2026

---

## 1. Deux registres, deux indicateurs

La continuité et la reprise répondent à deux questions différentes, et le dossier les traite par deux briques distinctes.

| | **Continuité** — plan de continuité d'activité | **Reprise** — plan de reprise d'activité |
| --- | --- | --- |
| Question posée | Le service reste-t-il disponible ? | Le service est-il reconstruit à partir d'un état connu ? |
| Mécanisme | Réplication entre nœuds, gestion de la disponibilité | Sauvegarde dédupliquée, copie secondaire |
| Ce qui est perdu | Du temps | De la donnée |
| Indicateur | **RTO**, durée d'indisponibilité | **RPO**, quantité de données |
| Valeur Santélia | 2 min 24 s constatées | 12 h 30 au pire |
| Ne protège pas de | Une suppression, une corruption, qu'elle réplique fidèlement | L'indisponibilité, il faut restaurer |

**Les deux indicateurs sont orthogonaux.** Le cluster rend la prise de rendez-vous disponible en deux minutes vingt-quatre, mais si la dernière sauvegarde a douze heures, la clinique rouvre avec des rendez-vous de la veille. Une architecture rapide n'est pas une architecture sans perte, et l'inverse est vrai aussi. C'est la raison pour laquelle le cahier des charges porte deux cibles et non une seule.

## 2. Les sigles, une fois

| Sigle | Nom | Ce qu'il mesure | Unité | Santélia | Nature |
| --- | --- | --- | --- | --- | --- |
| **RTO** | Objectif de délai de rétablissement | Une durée d'indisponibilité visée | minutes | **5 à 10 min** | Objectif du client |
| **DIMA** | Durée d'indisponibilité maximale admissible | La même chose, en vocabulaire de gestion de crise | heures | 6 h | Donnée métier |
| **RPO** | Objectif de point de reprise | Une quantité de données acceptée en perte | heures | **12 h 30** | Calculé |
| **PDMA** | Perte de données maximale admissible | La même chose, en vocabulaire de gestion de crise | heures | 12 h 30 | Calculé |
| **RTA** | Délai de rétablissement réel | La durée effectivement constatée | minutes | **2 min 24 s** | Mesuré |
| **MTTD** | Délai de détection | Le temps avant de savoir que le service est tombé | secondes | **5 s** | Mesuré |
| **MTTR** | Délai moyen de réparation | La moyenne des réparations sur un parc | minutes | — | Non calculable |

**RTO et RTA portent des noms proches et des natures opposées.** Le premier est un engagement pris devant le client, le second un fait relevé sur une maquette. Confondre les deux revient à annoncer une mesure comme une garantie.

**Et le RTO doit rester sous le DIMA**, sinon l'engagement autorise le dommage qu'il prétend éviter. Ici : 2 min 24 s constatées, 10 min exigées, 6 h tolérables. Deux ordres de grandeur de marge.

## 3. Ce qui est mesuré

Chaque valeur sort d'un journal ou d'une page témoin, jamais d'une estimation.

| Grandeur | Valeur | Instrument | Relevé le |
| --- | --- | --- | --- |
| Retour du service après perte d'un nœud | **144 s** | Surveillance automatique à la seconde | 05/10, 11:38:40 → 11:41:04 |
| Détection de la perte du nœud | **6 s** | Journal du gestionnaire de disponibilité | 05/10, 11:38:46 |
| Décision de reprise | **2 min 06 s** | Journal du gestionnaire de disponibilité | 05/10, 11:40:46 |
| Démarrage effectif de la machine | **10 s** après décision | Journal du gestionnaire | 05/10, 11:40:56 |
| Réponse du service après démarrage | **8 s** | Page témoin interrogée par le test | 05/10, 11:41:04 |
| Détection d'un service HTTP arrêté | **5 s** | Horodatage de la console de supervision | 04/12, 18:32:21 → 18:32:26 |
| Sauvegarde initiale | **12 s**, 82 % réutilisé | Journal de sauvegarde | 08/10, 10:36 |
| Sauvegarde suivante | **9 s**, 98 % réutilisé | Journal de sauvegarde | 12/10, 13:02 |
| Restauration de 8 Gio | **9,27 s** | Journal de restauration | 08/10 |
| Copie, première passe | **442,898 Mio**, 363 blocs | Journal de synchronisation | — |
| Copie, seconde passe | **16,43 Mio**, 32 blocs | Journal de synchronisation | — |

**La chronologie complète d'une bascule, et c'est le tableau à savoir refaire de tête.** Coupure du nœud à 11:38:40, nœud détecté injoignable six secondes plus tard, ressource déclarée perdue à 11:39:36, décision de reprise à 11:40:46, machine démarrée à 11:40:56, service répondant à 11:41:04. Cent quarante-quatre secondes au total.

**Le point que cette chronologie démontre.** L'hyperviseur considère une machine démarrée bien avant que le service rendu ne le soit : décision à 11:40:46, démarrage dix secondes plus tard, réponse huit secondes après. Un indicateur calculé sur l'état de la machine serait donc optimiste. L'engagement se mesure sur la réponse du service, comme cela a été fait.

## 4. Ce qui est calculé

Ces valeurs ne sont pas relevées, elles sont déduites. Le calcul est reproduit pour être refait par le lecteur.

| Grandeur | Calcul | Résultat |
| --- | --- | --- |
| **Perte de récupération** | Écart entre deux sauvegardes, 02:00 et 14:00, soit 12 h, plus 30 min de propagation vers la copie | **12 h 30** |
| **Perte de disponibilité** | Intervalle de réplication entre nœuds | **15 min** |
| Rythme de lecture de la sauvegarde | 8 GiB lus en 11 s | **744,7 MiB/s**, cohérent avec le journal |
| Débit de restauration | 8,59 GB restitués en 9,27 s | **926 Mo/s** |
| Données non déjà présentes dans l'entrepôt | 8 GiB moins 6,59 GiB réutilisés | **1,41 GiB**, soit 18 % de la machine |
| Taux de réutilisation d'une sauvegarde suivante | 7,88 GiB réutilisés sur 8 GiB | **98 %** |

**Un écart de journal qui s'explique, et qu'il faut savoir expliquer.** La restauration annonce 884 Mo/s alors que le relevé donne 926 Mo/s pour 8 Gio en 9,27 s. Les deux chiffres sont justes : le journal mesure le débit sur les seuls blocs lus, et près d'un tiers de l'image est fait de blocs nuls qui ne traversent jamais le réseau. À 884 Mo/s, 8 Gio prendraient 9,72 s. Deux périmètres, pas deux erreurs.

**Ce que la deuxième passe de copie démontre.** 442,898 Mio au premier passage, 16,43 Mio au second pour la même machine. L'archive déjà présente n'est pas retransférée, et seuls les blocs absents de l'entrepôt local traversent le réseau. Le primaire déduplique à l'écriture, le secondaire à la lecture.

## 5. Ce qui n'est pas calculable dans ce projet

| Grandeur | Pourquoi elle manque | Ce qu'il faudrait |
| --- | --- | --- |
| **Taux de disponibilité annuel** | Un seul incident mesuré ne donne aucune fréquence | Un historique, ou une hypothèse de fréquence assumée |
| **Délai moyen de réparation** | Une moyenne suppose un parc et plusieurs incidents | Plusieurs machines, plusieurs pannes |
| **Rétablissement après perte de l'hôte physique** | Le cluster tient sur une seule machine, elle n'a pas été mise en panne | Une seconde machine physique |
| **Rétablissement après corruption ou perte de site** | Aucun scénario de ce type n'a été provoqué | Un test de restauration complet et un site distant |
| **Durée maximale tolérable** | C'est une donnée métier, pas technique | Une interview du client, pas un calcul |
| **Temps de restauration d'une machine de 40 Go** | Seule une machine de 8 Gio a été restaurée | Une extrapolation, à annoncer comme telle |

**Une disponibilité ne se déduit pas d'un incident.** 144 s d'arrêt représentent 99,9995 % d'une année si l'incident ne se reproduit jamais, et 99,977 % avec cinquante incidents. Le même temps d'arrêt donne deux taux séparés d'un facteur vingt. Annoncer un pourcentage sans annoncer la fréquence supposée revient à choisir son résultat.

## 6. Les deux pertes, en une seule table

C'est le tableau qui résume le dossier. S'il n'en fallait qu'un, ce serait celui-là.

| | **Perte de disponibilité** | **Perte de récupération** |
| --- | --- | --- |
| Cause type | Nœud qui tombe, disque qui meurt | Suppression, corruption, rançongiciel, erreur de manipulation |
| Mécanisme | Réplication et gestion de la disponibilité | Sauvegarde dédupliquée et copie secondaire |
| Rythme | 15 min | Deux fois par jour, propagation sous 30 min |
| **Perte maximale** | **15 min** | **12 h 30 au pire** |
| Rétablissement | **2 min 24 s** mesurées, cible de 5 à 10 min | Restauration mesurée à 9,27 s pour 8 Gio |
| Angle mort | Réplique aussi les erreurs | Ne rend pas le service disponible |

**Ce que la copie ajoute, et ce qu'elle n'ajoute pas.** Elle ne réduit pas la perte de récupération, elle en réduit le délai de propagation. C'est une propriété de fiabilité de la copie, pas de fraîcheur de la donnée.

## 7. Quatre chiffres à ne pas annoncer

| À ne pas dire | Pourquoi |
| --- | --- |
| « 30 minutes de perte » | C'est le délai de propagation vers la copie, pas une perte de données. La perte est de 12 h 30, d'un facteur 25 |
| « 99,99 % de disponibilité » | Aucune fréquence d'incident n'est établie, le taux serait choisi et non mesuré |
| « Un délai moyen de réparation » | Aucun parc, aucune moyenne possible |
| « Une stratégie 3-2-1 complète » | Trois copies et deux supports, oui. Mais la troisième copie vit sur une seconde machine du même lieu : le volet hors site n'est pas couvert |

---

## 8. Renvois

| Objet | Document |
| --- | --- |
| Cibles contractuelles du client | Cahier des charges |
| Mesure de la perte de disponibilité | Test de recette HA |
| Calcul de la perte de récupération | Sauvegarde et restauration |

---

*Documentation technique — continuité et reprise : ce que chaque chiffre démontre, et ce qu'il ne démontre pas.*
