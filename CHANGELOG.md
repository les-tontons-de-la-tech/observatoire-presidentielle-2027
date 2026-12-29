# Journal des mises à jour — Observatoire des sondages · présidentielle 2027

Ce fichier et `content/observatoire.json` portent le même journal. Le JSON est la source affichée sur
le site (page d'accueil : les trois dernières ; page Agrégation, section « Citer un chiffre » : tout) ;
ce fichier est la version lisible dans le dépôt.

**Règle : aucun chiffre ne change sans une ligne ici.** Un chiffre qui bouge sans explication est un
chiffre qu'on ne peut plus citer.

---

## 29 décembre 2026

**DONNÉES — Veille législative : le jeu de données `donnees.json` publié.**
La page `/observatoire/lois/` n'offrait qu'un document HTML de 397 Ko ; elle publie désormais
`/observatoire/lois/donnees.json` (272 textes, 10 275 scrutins de la 17e législature) : vote sur
l'ensemble avec la ventilation par groupe (pour, contre, abstentions, non-votants, absents,
effectif), puis tous les scrutins d'un texte avec date, objet, sort, décompte et lien vers la page
officielle de l'Assemblée. La ventilation par groupe n'est portée que par le vote décisif de chaque
texte — la répéter sur 10 000 amendements faisait 35 Mo. Le lien est déclaré dans le head de la page
(`alternate application/json`) et affiché sur la page. Aucun chiffre ne change.

## 28 décembre 2026

**CORRECTION — Veille législative : métadonnées restaurées, page anglaise figée retirée.**
La page française des lois votées avait perdu, au passage à `veille_votes.py` le 2 novembre, son
hreflang, son JSON-LD, ses balises Twitter complètes et son robots d'indexation ; sa jumelle
anglaise, plus régénérée depuis le 17 novembre, servait des chiffres périmés. Le head de la page
française est complet (hreflang fr + x-default, Open Graph et Twitter, Article JSON-LD), la page
anglaise est archivée et redirigée en 301 vers `/observatoire/lois/`, et le sitemap du site ne la
déclare plus. Aucun chiffre ne change.

## 24 décembre 2026

**CHIFFRES — Scrutin avancé d'une semaine : premier tour le 11 avril 2027, second tour le 25 avril
2027.** La Présidence de la République a annoncé le 23 décembre 2026, après une nouvelle
consultation des forces politiques, que le premier tour aura lieu le dimanche 11 avril 2027 et le
second tour le dimanche 25 avril 2027 — une semaine plus tôt que les dates arrêtées en Conseil des
ministres le 1er juillet 2026 (18 avril et 2 mai). En Guadeloupe, Martinique, Guyane,
Saint-Pierre-et-Miquelon, Saint-Barthélemy, Saint-Martin et Polynésie française, le vote a lieu le
samedi précédent, 10 et 24 avril. Source : communiqué de la Présidence de la République relayé par
info.gouv.fr (`https://www.info.gouv.fr/actualite/presidentielle-2027-les-dates-officielles`).

**SUIVI —** `SCRUTINS` porte les deux nouvelles dates ; le compte à rebours, la date du premier tour
affichée sur l'agrégation, la date longue du chrono, le schéma de publication et la suspension
légale la veille et le jour de chaque tour (article 11 de la loi du 19 juillet 1977) en dérivent.
La date du premier tour n'est plus écrite en dur sur l'agrégation : elle est calculée depuis
`SCRUTIN_1`. `data/candidats2027.json` (`scrutins`) porte les nouvelles dates et la source. Aucun
sondage, aucun niveau et aucun agrégat ne change.

**DÉFAUT CORRIGÉ —** la phrase d'accroche de la page « Les candidats » affichait l'année deux fois
(« 18/04/2027 et 02/05/2027 2027 ») : le millésime écrit en dur suivait déjà une date complète.

---

## 23 décembre 2026

**MÉTHODE — Le bulletin de référence passe aux 13 noms de H150 : Tondelier sort de la tolérance, Polony n'est plus moyennée.** Marine Tondelier, retirée le 30 novembre 2026, ne se présente plus : elle sort de la liste de tolérance. Conséquence mesurée : le verrou précédent (H170, 14 noms) ne tenait que par elle — trois de ses quatre enquêtes (Ipsos BVA 3/12, IFOP 9/12, ELABE 11/12) étaient des tables à quinze noms qui la contenaient, et sans elle H170 retombait à une seule enquête (IFOP 16/12). Harris Interactive teste depuis le 3 décembre une liste de treize noms sans Natacha Polony. `SCENARIO_FORCE` porte désormais les treize noms de H150 — les quatorze de H170 moins Polony — et `ENTRANTS_SCENARIO` est réduit à Polony seule : sans elle la liste exacte ne compte que deux enquêtes Harris, sous le seuil de trois ; tolérée, elle n'est pas moyennée (1 % chez IFOP le 16/12). Mesure : **3 enquêtes agrégées** (Harris 3/12, IFOP 16/12, Harris 17/12), **2 instituts**, terrain du **3 au 17 décembre**, somme du noyau **99,6 %**. Déplacement des niveaux (David Lisnard 15,0 → 16,7 ; Gabriel Attal 3,0 → 4,2 ; Édouard Philippe 6,9 → 6,0 ; Marine Le Pen 30,3 → 31,2) : c'est la perte des tables ELABE et Ipsos, pas un mouvement d'opinion.

**COÛT ASSUMÉ —** deux enquêtes Harris sur trois, amplitude de 2 points sur Jean-Luc Mélenchon et Éric Zemmour, série hebdomadaire réduite à un point (Δ7 et Δ28 vides faute de trois enquêtes par échéance). Alternatives écartées : la famille à dix noms (5 enquêtes, 3 instituts, 98,2 %) repose sur des questionnaires réduits, sans Attal ni Retailleau (Le Pen 32,6 ; Lisnard 18,1 ; Philippe 8,2) — dilution, pas mouvement ; garder H170 exigeait Tondelier.

**CONTRÔLES —** le verrou porte un tuple trié de 13 noms (label amont H150), une seule colonne par enquête, les textes de méthode FR/EN, le README et le journal disent la nouvelle liste ; générateurs et tests du dépôt relancés avant publication.

---

## 18 décembre 2026

**MÉTHODE — Le bulletin de référence passe aux 14 noms de H170 : Tondelier sort, Attal, Villepin, Riner et Polony entrent dans la moyenne.** La référence publiée moyennait une candidate retirée : Marine Tondelier a renoncé le 30 novembre 2026 au profit de Jean-Luc Mélenchon, et pesait encore 2,3 % du bulletin. Ses entrants, tous déclarés (Gabriel Attal, Dominique de Villepin, Teddy Riner, Natacha Polony), pesaient 5,2 % (somme du noyau 94,8 %) : au-delà de 5 %, ils relèvent du noyau moyenné. Plus aucune enquête ne testait la liste H113 après le 11 décembre : les quatre tables IFOP du 14-16 décembre sont à 14 noms sans Tondelier (H170) ou réduites à 8-10 noms. `SCENARIO_FORCE` porte désormais les quatorze noms de H170 — les onze de H113 moins Tondelier, plus Attal, Villepin, Riner et Polony — et `ENTRANTS_SCENARIO` est réduit à Marine Tondelier seule (ELABE et IFOP la testaient encore le 11/12, à 1,5 %) ; Karim Bouamrane en sort, retiré le 3 décembre. Mesure : **4 enquêtes agrégées** (Ipsos BVA 3/12, IFOP 9/12, ELABE 11/12, IFOP 16/12), **3 instituts**, terrain du **3 au 16 décembre**, somme du noyau **98,4 %**. Coût assumé : la série hebdomadaire repart au 3 décembre, la colonne 28 jours reste vide tant que le scénario n'a pas un mois d'historique, J-14 ne porte qu'une enquête. Déplacement des niveaux (Édouard Philippe 9,4 → 6,9 ; David Lisnard 11,3 → 15,0 ; Bruno Retailleau 4,2 → 2,6) : ce n'est pas un effet de questionnaire — sur les trois mêmes enquêtes du 3 au 11 décembre, H113 donne Philippe 7,1 et Lisnard 14,7 — mais l'inertie de l'agrégat publié, qui mêlait encore 32 enquêtes depuis le 10 septembre.

**CONTRÔLES —** le verrou porte un tuple trié (`polls_exact` = 1, `polls_in_scenario` = 1), les textes de méthode FR/EN, le README et le journal disent la nouvelle liste ; les générateurs et les tests du dépôt sont relancés avant publication.

---

## 7 décembre 2026

**MESURE D'AUDIENCE — Les 334 pages de la veille législative étaient hors mesure, elles sont désormais suivies.** La page publique `/observatoire/lois/` est produite par `veille_votes.py`, qui n'appelait jamais `G.matomo()` : l'appel se trouvait dans `veille_lois.py`, l'ancien générateur, ce qui faisait croire à un défaut de rendu alors que le mauvais fichier était simplement inspecté. Un appel `{V.G.matomo()}` a été ajouté à l'en-tête commun de `veille_votes.py`, donc à l'arbre entier — 263 textes, 10 362 scrutins, 334 pages HTML, 33 Mo — et non à la seule page d'index. L'écart est total, pas partiel : aucune page de cet arbre ne portait de marqueur avant le correctif.

**EFFET MESURÉ —** 330 pages sur 334 portent le marqueur après régénération, compté en occurrences de `_paq` et non en lignes. Non-régression du texte extrait, balises de script et de style retirées : **1 212 678 mots avant comme après**, l'unique différence étant le bloc de mesure. Empreinte du fichier local comparée à celle de la page servie pour écarter un simple retard de déploiement : identiques.

**RESTE À TRANCHER —** Les 4 pages sans marqueur ne sont pas un reste de la correction : ce sont des répertoires orphelins d'anciens slugs, doublons de fiches texte dont le titre a changé depuis (par exemple `…visant-a-creer-un-corps-de-fonctionnaires-de-categorie-b-pour` à côté de `…creant-un-corps-de-fonctionnaires-de-categorie-b-pour-les-acc`). Ils répondent 200 en production. Leur suppression est destructrice et demande l'accord de l'auteur ; un renvoi 301 relève de l'infrastructure. Second point : la page anglaise `/en/observatoire/lois/` vient toujours de `veille_lois.py` et décrit l'ancien corpus, le numérique seulement — elle ne traduit plus la page française, qui couvre huit thèmes.

---

## 5 décembre 2026

**MÉTHODE — Le bulletin de référence est verrouillé sur les onze noms de H113.** Le 2 décembre, la règle automatique — la liste testée le plus récemment parmi celles qui comptent au moins trois enquêtes sur 90 jours — a fait passer la page de H113 (onze noms, 22 enquêtes agrégées, six instituts, noyau à 96,9 %) à H121 (neuf noms, 3 enquêtes, deux instituts seulement). Le bulletin publié plaçait alors Édouard Philippe à 17,6 %, un niveau qui n'existe que dans les questionnaires sans David Lisnard : dès qu'il figure au questionnaire, Philippe tombe à 8-10 et Lisnard prend 15 à 16,5 (IFOP, terrain 27-30 novembre, 1 820 personnes). Le scénario est désormais fixé à la main (`SCENARIO_FORCE`, transmis à `aggregate()` par `scenario_sign`), et Natacha Polony entre dans les entrants tolérés : elle figure sur 7 enquêtes de premier tour en 90 jours, jusqu'au 30 novembre, dont la vague IFOP à 16 noms — la plus fraîche du corpus.

**EFFET MESURÉ —** 3 → 26 enquêtes agrégées, 2 → 7 instituts, dernière enquête du 26 au 30 novembre, le noyau totalise 95,7 %. Contre le relevé du 1er décembre : Édouard Philippe 11,6 → 10,6, David Lisnard 8,8 → 9,6, Marine Le Pen 32,6 → 32,4, Raphaël Glucksmann 11,1 → 10,6 ; aucun autre écart au-delà de 0,5 point. L'écart maximal avec la prévision bayésienne (arrêtée au 30 novembre) tombe de 8,0 à 1,5 point. Les colonnes 7 et 28 jours redeviennent calculables : elles affichaient 0,0 sur sept jours et « — » sur 28, faute d'enquêtes dans le scénario.

**CONTRÔLES —** Générateurs relancés un par un (`generate.py`, `candidats.py`, `workflow.py`, `backtest2022.py`, `backtest2017.py`), les trois tests du dépôt passés, puis comparaison **mot à mot** des 344 pages de `site/` avec la version publiée : seules les pages d'accueil et d'agrégation changent (chiffres, dates, scénario, textes de méthode) ; les pages législatives, candidats, rétro-tests et workflow sont identiques à l'horodatage près. `veille_lois.py` n'a pas été retenu dans les contrôles : il écrit l'ancienne page « textes numériques votés », que la production ne sert plus (la page publique est produite par `veille_votes.py`). Le texte de méthode de la page, le README et `content/observatoire.json` disent la règle réelle.

## 1er décembre 2026

**MÉTHODE — Karim Bouamrane entre dans les entrants tolérés.** Le questionnaire OpinionWay du 26 novembre (terrain 25-26, 1 020 personnes, 15 noms) est construit sur le noyau de 11 noms plus Gabriel Attal, Dominique de Villepin, Teddy Riner et Karim Bouamrane. Déclaré depuis le 1er juin 2026, ce dernier figurait sur 8 enquêtes de premier tour en 90 jours, dans des questionnaires de 13 à 15 noms ; un seul nom absent de `ENTRANTS_SCENARIO` suffisait à exclure l'unique enquête fraîche, et l'agrégation ne pouvait pas la reprendre d'elle-même. Natacha Polony reste dehors : ses questionnaires montent à 16 et 18 noms, et son ajout ne rendrait qu'une enquête de plus en ramenant le noyau à 96,3 %. La liste des entrants est désormais nommée dans la phrase de périmètre depuis la constante, pour qu'une phrase ne décrive jamais une règle qui n'est plus la sienne.

**CONSÉQUENCE — La page repasse du 19 au 26 novembre, sans mouvement d'opinion.** Mesure après ajout : 7 enquêtes sur la liste exacte, **22 agrégées** sur 180 jours, dernière enquête au **26 novembre** au lieu du 19, sept instituts. Le noyau totalise **96,9 %** au lieu de 97,4 % — la différence est la part des entrants, qui ne sont pas moyennés. Effet sur les niveaux : David Lisnard 9,0 → 8,8, Jean-Luc Mélenchon 18,0 → 17,8, Marine Tondelier 2,6 → 2,5 ; les huit autres écarts sont de 0,1 point ou moins. Chez OpinionWay, les entrants valent Gabriel Attal 4 %, Dominique de Villepin 2 %, Teddy Riner 2 % et Karim Bouamrane 0,5 % — rendus enquête par enquête, comme les autres.

---

## 26 novembre 2026

**MÉTHODE — La liste retenue devient un noyau, les entrants déclarés sont admis.** Les instituts changeaient de questionnaire sans changer de sujet : Harris Interactive (terrain 18-19 novembre) teste trois listes à 13 et 14 noms, toutes construites sur H113 plus Gabriel Attal, Dominique de Villepin et Teddy Riner — trois candidats déclarés dans `data/candidats2027.json`. Exiger l'égalité exacte de signature laissait donc la page sur 7 enquêtes arrêtées au 17 novembre, et la liste de référence excluait deux déclarés. Une enquête entre désormais dans l'agrégation si elle contient **tous** les noms du noyau et n'ajoute que des noms de `ENTRANTS_SCENARIO` ; seuls les noms du noyau sont moyennés. Mesure : 7 enquêtes sur la liste exacte, **16 agrégées** sur 180 jours (9 avec un ou plusieurs entrants), dernière enquête au **19 novembre**, six instituts. Un questionnaire à 16-18 noms (Ruffin, Hollande, Polony…) reste dehors : sa dilution n'a plus la même ampleur.

**CONSÉQUENCE — Le noyau totalise 97,4 %, et les niveaux bougent peu.** La moyenne porte sur 11 noms : elle vaut 97,4 % du total, la différence étant la part des entrants, qui ne sont pas moyennés. Effet mesuré sur les niveaux publiés : Édouard Philippe 12,8 → 11,6, Bruno Retailleau 5,4 → 5,0, Raphaël Glucksmann 11,5 → 11,1, Marine Le Pen 32,8 → 32,6 ; les six autres écarts sont de 0,2 point ou moins. La série hebdomadaire est recalculée avec la même règle : son total de noyau passe de 99,7 % (22/10) à 97,4 % (26/11), dérive de dilution et non mouvement d'opinion, et les enquêtes par point passent de 7 à 16 au dernier point.

**TABLEAU NOUVEAU — Les entrants sont rendus enquête par enquête, jamais moyennés.** Un bloc « Les entrants sur les questionnaires récents » donne le niveau d'Attal, Villepin et Riner chez chaque institut, avec une fourchette quand une même enquête publie plusieurs tableaux. Motif : deux enquêtes de la même vague ne font pas une moyenne, et les instituts ne sont pas d'accord entre eux — Marine Tondelier vaut 5 chez YouGov (12-17/11) et 1 chez Harris (18-19/11) sur la même liste, à deux jours d'intervalle. C'est ce désaccord qui interdisait de basculer le tableau principal sur cette liste.

**DÉFAUT CORRIGÉ — Dominique de Villepin n'apparaissait nulle part sur la page des sondages.** Le tableau « toutes listes » n'affiche que douze lignes (`keep=12`) et la ligne « hors scénario » lisait ce même tableau tronqué : à 2 %, le candidat déclaré le 20 novembre était coupé, sans qu'aucune phrase ne le signale. La ligne lit désormais la liste complète (`keep=None`), en garde six noms et se contente d'un décompte pour les suivants ; elle porte aussi le libellé adapté au noyau (« ne font pas partie du noyau moyenné »).

---

## 17 novembre 2026

**VERSION ANGLAISE — Les sept pages de l'observatoire existent en anglais sous `/en/observatoire/`.** Accueil, Agrégation, Candidats, Rétro-test 2022, Rétro-test 2017, Veille législative et Workflow. La traduction est faite à la source, dans les gabarits, jamais par substitution sur le HTML produit : `m(français, anglais)` pour le texte de passage, `i18n.py` pour les libellés partagés, `workflow_i18n.py` pour la page technique, et des champs `<champ>_en` pour la couche de données (les 41 notices de candidature, les 3 sources de référence). Restes mesurés page par page sur les fichiers publiés, tous légitimes : accueil 1 bloc français sur 391 (« Debout la France »), Agrégation 5 sur 706, Candidats 4 sur 529, Veille législative 42 sur 1 023 (intitulés de textes et noms de groupes de l'Assemblée, qui sont des données et non de la prose), Rétro-test 2022 0 sur 266, Rétro-test 2017 2 sur 345, Workflow 0 sur 170.

**SÉLECTEUR DE LANGUE — FR | EN à côté du bouton de thème, au bord droit de la barre.** Deux commandes de lecture, pas de navigation : un bloc `barre_droite()` commun aux sept gabarits. Sans JavaScript — deux liens, `aria-current="true"` sur la langue courante, `hreflang` sur l'autre. Mesure au navigateur : même ligne, écart de 8 px, marge droite égale au padding du conteneur, dans les deux thèmes. Une langue dont la page n'existe pas encore est rendue inerte plutôt qu'en lien mort : ce que décide l'ensemble `PAGES_EN`.

**DÉFAUT CORRIGÉ — Trois générateurs ne rendaient plus depuis la mise au point du sélecteur.** Les constantes `NAV_WORKFLOW` et `NAV_LOIS` ont été remplacées par des fonctions dans `generate.py`, mais `backtest2022.py`, `backtest2017.py` et `workflow.py` les appelaient encore : leurs `render()` levaient une `AttributeError`, donc le cron de 18 h régénérait l'observatoire sans eux. Réparé, et les cinq générateurs relancés un par un — un import qui passe ne prouve rien, c'est le rendu qui casse.

**DÉFAUT CORRIGÉ — Les adresses des métadonnées anglaises pointaient une page inexistante.** `url_page()` construisait `/observatoire/en/…` alors que le site sert `/en/observatoire/…` : `og:url` et l'`@id` du JSON-LD désignaient une adresse morte sur toutes les pages anglaises. La page Workflow, elle, portait deux fois « observatoire » dans sa canonique (`/en/observatoire/observatoire/workflow/`), parce que `lien()` attend un chemin relatif à la racine de l'observatoire quand les tables de métadonnées sont indexées par l'adresse complète. Les deux formes sont désormais distinctes, et les canoniques se vérifient page par page sur l'URL servie.

**DÉFAUT CORRIGÉ — Le complément de navigation insérait un lien français dans les pages anglaises.** Le script qui ajoute l'entrée « Rétro-test 2017 » au menu repérait son ancre par son libellé : sur une page anglaise, il ne trouvait rien, puis — une fois l'ancre repérée par son adresse — y insérait malgré tout le lien français, parce qu'une page anglaise contient aussi des adresses françaises (le sélecteur). Corrigé : l'ancre se repère par adresse, et la langue se lit sur le chemin du fichier, jamais sur son contenu.

**MISE EN LIGNE — La route publique de l'anglais est en place.** `/en/observatoire` demandait une règle de proxy : sans elle, le préfixe tombait sur l'application Next.js et répondait 404. Une règle ajoutée en priorité 210, au-dessus du routeur du site, sur le même service que le français. Les sept pages anglaises répondent 200 avec leur titre, leur `lang="en"` et leur canonique ; le sélecteur fonctionne dans les deux sens.

**CONTRÔLES — Non-régression française, mesurée mot à mot.** Rendre la page avec le code d'avant et celui d'après, puis comparer les listes de mots : Workflow 915 → 916 mots (le seul ajout est le libellé « EN » du sélecteur), Candidats 3 238 = 3 238, Rétro-test 2022 4 029 = 4 029, Rétro-test 2017 3 099 = 3 099, Veille législative 5 444 = 5 444. `git status site/` ne prouve rien ici : `site/` est dans `.gitignore`.

**PUBLICATION — Le staging du cron couvre maintenant les deux modules de traduction.** `i18n.py` et `workflow_i18n.py` sont importés par les générateurs ; absents de la liste nommée de `simulation_daily.sh`, une modification de ces fichiers serait restée non validée puis aurait disparu au premier nettoyage de l'arbre.

**SÉLECTION — Jordan Bardella sort de l'indicateur « toutes listes ».** Les instituts le testent encore comme variante de la candidature du Rassemblement national, ouverte tant que l'inéligibilité de Marine Le Pen n'était pas tranchée ; la cour d'appel de Paris a statué et Marine Le Pen est déclarée depuis le 7 juillet 2026. Le garder dans la moyenne toutes listes comptait deux fois la même offre politique et plaçait en tête du tableau un nom qui ne sera pas sur le bulletin — 28 enquêtes à 34,8 %, aucun mouvement mesurable sur huit semaines. La sélection est explicite dans le code (`SANS_CANDIDATURE`, `generate.py`) et dite sous le tableau, dans les deux langues. Mesure après régénération : aucun autre niveau ne bouge (Marine Le Pen reste à 34,1 %, Mélenchon 17,1 %, Philippe 14,9 %), et la douzième ligne revient à Marine Tondelier (3,1 %), qui suivait juste derrière.

**PRÉSENTATION — Le périmètre dit maintenant à quoi servent ses deux fenêtres.** « 1er tour, 90 derniers jours : 146 » voisinait avec « Sondages agrégés, 180 j : 22 » : à la lecture, 124 enquêtes semblaient perdues, alors que l'écart est la règle du scénario. Les trois lignes nomment désormais leur rôle — « 1er tour, toutes listes — 90 derniers jours » (146), « Testant le scénario — 90 derniers jours » (19), « Agrégés — scénario H67, 180 derniers jours » (22) — et une phrase sous le bloc donne la chaîne complète : les 146 ne sont pas toutes agrégées, seules celles qui testent la liste retenue entrent dans la moyenne, la fenêtre de 180 jours n'en ajoutant que 3. Le libellé anglais composait « 90 last days » : les libellés sont construits hors du gabarit, parce que l'ordre des mots diffère entre les deux langues. Le digest quotidien aligne les mêmes trois nombres au lieu d'opposer 146 et 22. Aucun chiffre ne change.

## 16 novembre 2026

**DONNÉES — Deux notices extraites, la page repasse du 5 au 13 novembre.** La compilation amont s'arrêtait à l'enquête du 10 novembre et n'avait pas repris les deux notices parues depuis. Elles sont extraites des documents de la Commission des sondages : ELABE (terrain 12-13 novembre, 1 500 interrogés, six configurations de premier tour) et OpinionWay (10-12 novembre, 1 001 interrogés, deux configurations), soit huit tableaux d'intentions dont chacun somme à 100,0. La page compte 400 enquêtes, dont 146 sur les 90 derniers jours, et sa dernière enquête est celle du 13 novembre.

**MÉTHODE — Le scénario retenu est désormais la liste testée le plus récemment, pas la plus nombreuse.** H42 (dix noms) n'était plus testée par aucun institut depuis le 5 novembre : elle comptait encore 20 enquêtes sur 90 jours et gardait donc la tête, alors que la donnée allait jusqu'au 10. La règle retient maintenant, parmi les listes qui comptent au moins trois enquêtes sur la fenêtre de 90 jours, celle dont la dernière enquête est la plus récente. Elle désigne H67 (onze noms, avec Gabriel Attal et Édouard Philippe), testée par six instituts, 19 enquêtes dans la fenêtre et 22 agrégées. Conséquence sur les niveaux : Marine Le Pen 34,3 %, Jean-Luc Mélenchon 16,2 %, Édouard Philippe 12,7 % et Gabriel Attal 6,1 % — Philippe perd 3,5 points par rapport à la liste à dix noms (16,2 %) parce qu'Attal y entre : les deux séries mesurent deux questionnaires différents et ne se comparent pas. La série hebdomadaire est recalculée et verrouillée sur H67 ; la phrase de méthode de la page et le README disent la nouvelle règle.

**DÉFAUT CORRIGÉ — L'identité d'un tableau se lit sur ses candidats, pas sur son numéro d'hypothèse.** `integrer_tables.py` dédoublonnait sur `institut + dates + hypothèse` ; l'amont renumérotant ses hypothèses, une même enquête servie sous une autre étiquette passait pour une seconde. Cas mesuré : OpinionWay des 21-22 octobre, déjà en couche locale et proposée de nouveau sous un identifiant neuf — elle aurait été comptée deux fois dans la série « toutes listes ». Le dédoublonnage porte maintenant sur l'ensemble des candidats testés, avec le cas résiduel d'un nom passé sous 1 % (sous-ensemble strict, mêmes valeurs) traité comme la même enquête. Réexécution vérifiée : 8 tableaux retenus au premier passage, 0 au second, aucun doublon dans la couche.

**CONTRÔLES — Ce qui a été vérifié.** Chaque tableau somme à 100,0 et chaque nom a été rapproché de `candidats.csv` avant écriture ; les six configurations ELABE et les deux OpinionWay ont été affectées sur l'ensemble exact des candidats testés (H50, H52, H67, H114, H133, H134, H135, H91), deux hypothèses nouvelles étant créées pour les configurations inédites. Limite inchangée et affichée : les marges des enquêtes importées sont calculées sur l'échantillon total, alors que l'amont utilise parfois la base des intentions exprimées.

## 4 novembre 2026

**DONNÉES — Sept notices extraites, la page repasse du 8 au 29 octobre.** La compilation amont sert la même dernière enquête depuis le 8 octobre et son dépôt n'a plus rien intégré depuis le 16 : la page annonçait donc « dernière enquête 08/10/2026 » alors que sept notices avaient paru depuis. Elles sont désormais extraites des documents publiés par la Commission des sondages, une par une, sans passer par la compilation : OpinionWay (13-14 octobre, 978 interrogés ; 21-22 octobre, 973), ELABE (14-16 octobre), Harris Interactive (19-21 octobre, 2 094), Cluster17 (19-22 octobre), Ipsos BVA (21-22 octobre, 1 500), IFOP (27-29 octobre, 1 501). 24 tableaux d'intentions de vote au total, sur six instituts, dont 4 portent le scénario agrégé (H42) et font passer la dernière enquête agrégée du 8 au 29 octobre. Trois tableaux ELABE ont été écartés : ce sont des duels de second tour à deux candidats, hors du périmètre du premier tour.

**CONTRÔLES — Ce qui a été vérifié, et ce qui ne l'a pas été.** Chaque tableau retenu somme à 100,0 ; chaque nom est rapproché de `candidats.csv` avant écriture, et un nom inconnu fait rejeter le tableau plutôt que d'être deviné ; l'affectation de chaque tableau à une hypothèse se fait sur l'ensemble exact des candidats testés. Trois recoupements de presse confirment les ordres de grandeur : Harris 33 à 35 % pour Marine Le Pen, Ipsos 32 à 33,5 %, Cluster17 30,5 à 33 %. Deux limites restent affichées : les marges des enquêtes importées sont calculées sur l'échantillon total, alors que l'amont utilise parfois la base des intentions exprimées — les nôtres sont donc un peu plus étroites ; et les notices sont lues par un programme, pas relues ligne à ligne par un humain, ce qui est précisément la raison du contrôle de somme et du contrôle des noms.

**MÉCANISME — L'apport local s'efface tout seul le jour où l'amont reprend.** Les enquêtes extraites vivent dans `data/polls_importes.json`, une couche locale que `generate.py` fusionne au flux amont au moment du rendu. La compilation reste prioritaire : une enquête déjà présente chez elle n'est jamais doublée (dédoublonnage sur institut + dates de terrain + hypothèse, et sur `poll_id`), et une enquête qu'elle publiera plus tard écartera la nôtre automatiquement. La chaîne quotidienne n'a pas changé d'un caractère. Pour revenir strictement à l'amont, sans toucher au fichier : `OBS_SANS_IMPORT=1 python3 generate.py` — vérifié, la page repasse alors à 304 enquêtes et au 8 octobre. Les enquêtes concernées portent † dans le tableau des sondages ; la mention de source en pied de page et la carte « Une source unique, citée » disent désormais qui a produit quoi.

## 3 novembre 2026

**VEILLE — La liste des candidats est confrontée à la liste amont de MieuxVoter, et son ancienneté est mesurée.** La veille hebdomadaire ne lisait qu'une source, le dossier de LCP : elle signalait les articles parus sans jamais dire si notre fichier divergeait d'une autre liste publique, ni depuis quand il n'avait pas été vérifié. Elle lit désormais `candidats.csv` du dépôt MieuxVoter/presidentielle2027 (72 noms, avec dates d'annonce et de retrait) et affiche à chaque passage : les retraits documentés en amont, les personnes annoncées là-bas et absentes de notre liste, et les contradictions, c'est-à-dire une ligne déclarée chez nous que l'amont date comme retirée. Une liste vérifiée depuis plus de 21 jours est signalée comme telle. Le contrôle est en lecture seule : le fichier éditorial n'est jamais modifié par la veille. Mesure du 3 novembre : aucun candidat annoncé en amont ne manque à notre liste, sept retraits sont documentés en amont (Jordan Bardella 07/07, Gérald Darmanin 25/08, François Bayrou 06/03, Laurent Wauquiez 01/07, Clémentine Autain 11/07, Sandrine Rousseau 30/06, Philippe Poutou 10/04), aucune contradiction. La date de vérification du fichier n'avançait qu'aux semaines sans changement : elle se lit maintenant avec son ancienneté, pas comme une promesse.

## 2 novembre 2026

**PAGE — La veille législative couvre désormais toutes les lois votées, avec le vote par groupe politique.** La page `/observatoire/lois/` suivait 7 textes du périmètre numérique. Elle suit maintenant **244 textes et 9 260 scrutins publics** de la 17e législature, du 14 octobre 2024 au 30 octobre 2026 : 187 textes ont fait l'objet d'un vote sur l'ensemble, 182 ont été adoptés et 5 rejetés. Chaque carte porte le vote décisif, la ventilation des douze groupes politiques — position dominante, pour, contre, abstentions, non-votants, absents, effectif, répartition — puis la liste complète des scrutins du texte, chaque objet renvoyant à la page officielle du scrutin à l'Assemblée. Les positions par groupe sont recalculées depuis les décomptes nominatifs : le champ `positionMajoritaire` publié par l'Assemblée contredit ses propres chiffres et n'est jamais repris. Contrôle passé sur la construction : la somme des voix des groupes égale la synthèse officielle pour 227 votes sur 227.

**MÉTHODE — Le classement se fait par scrutin, d'après le dispositif de l'amendement, et non par le titre du texte.** Une première version classait les textes sur leur intitulé : le projet de loi de finances pour 2027, intitulé « finances », n'apparaissait donc pas dans le thème Numérique alors qu'il contient un amendement créant une taxe sur les flux de données. Chaque scrutin est désormais classé sur le **dispositif officiel de son amendement**, lu sur assemblee-nationale.fr ; le titre du texte ne sert qu'à défaut. La grille compte 13 thèmes et 62 sujets. Trois défauts silencieux ont été corrigés en chemin : le mot « primes » faisait classer l'amendement sur les données en Travail, l'expression « données numériques » manquait à la grille, et les numéros de scrutin tantôt entiers tantôt chaînes empêchaient la correspondance entre le scrutin et son dispositif.

**TEXTE — Chaque vote porte une notice rédigée depuis la source officielle.** La page de référence expliquait les votes ; la nôtre ne le faisait pas. Chaque scrutin affiché reçoit 1 à 3 phrases construites sur le seul dispositif officiel de son amendement, avec interdiction d'ajouter un chiffre, une date ou un nom absent du texte, et obligation de répondre « VIDE » si la source ne permet pas de dire ce que fait la mesure — 12 textes sont dans ce cas et restent sans notice. Le résultat du vote est ajouté par le programme avec les chiffres du scrutin, jamais par le modèle : une notice ne peut donc pas annoncer un décompte faux. 787 notices par scrutin existent au 2 novembre 2026 ; un scrutin non encore lu n'en reçoit pas, plutôt qu'une notice approximative.

**AUTOMATISATION — Mise à jour quotidienne et publication vérifiée, avec des bornes.** `scripts/veille_votes_quotidien.sh` s'exécute chaque jour à 06:50 (Europe/Paris) : moisson des amendements nouveaux, rédaction des notices manquantes, rendu, publication vers le VPS B, puis contrôle HTTP de la page effectivement servie et de son bandeau de fraîcheur. Sortie vide = succès ; un contrôle impossible est traité comme un incident. Les deux étapes coûteuses sont plafonnées à 400 éléments par passage et écrivent au fur et à mesure : un premier passage sur 2 500 amendements non lus durait vingt minutes et sortait de la fenêtre du cron, en perdant tout en cas d'interruption. Le stock se résorbe, les scrutins récents passent toujours en premier. Le cron hebdomadaire du lundi, qui publiait la même page soixante-dix minutes plus tard avec un second `rsync --delete` sur le même arbre, est **mis en pause** : un seul job produit désormais cette page. `veille_lois.py`, qui produisait l'ancienne page, reste dans le dépôt mais ne publie plus.

**NAVIGATION — Pagination de l'ensemble des textes suivis.** L'accueil n'affichait que les plus récents. Les 244 textes sont désormais parcourables par pages de 20, avec une barre numérotée ; chaque thème est paginé de la même façon.

## 14 octobre 2026

**DONNÉES — Natacha Polony entre dans la liste des candidats.** Natacha Polony, 51 ans, essayiste, ancienne directrice de la rédaction de Marianne et directrice de la revue L'Audace !, a annoncé sa candidature le 14 octobre 2026 au matin, en exclusivité sur France Inter : « Nous sommes dans le chaos, la situation m'oblige, donc oui je suis candidate à l'élection présidentielle. » Elle avait lancé son mouvement début septembre 2026 pour « tous les orphelins de la politique » et déposé le 29 septembre les statuts de son association de financement électorale. La ligne la classe en candidature déclarée et la range dans la gauche, ses références revendiquées étant le « gaullisme social » de Philippe Séguin et la gauche républicaine de Jean-Pierre Chevènement. Sources : France Inter, L'invité de 7h50 (14/10/2026) ; Le Figaro (14/10/2026) ; La Nouvelle République (30/08/2026). Aucun chiffre de sondage ne change, et aucun sondage publié à ce jour ne teste son nom.

**SOURCES — La veille des candidatures suit désormais le dossier de LCP.** L'article de recensement de LCP (« Présidentielle 2027 : qui sont les candidats ? ») n'était plus mis à jour depuis le 24 septembre 2026 : la veille hebdomadaire du lundi pouvait donc rester muette des semaines entières sur des déclarations réelles. Elle suit désormais le dossier « Présidentielle 2027 », dont la date de dernière modification est lisible et dont la grille donne les derniers titres publiés, chacun avec sa date. Quand quelque chose bouge, le message nomme les articles apparus et, pour chacun, les personnes de notre liste qu'il concerne. La source a été mesurée avant d'être branchée : 12 articles lus, une date de modification au 14 octobre, et aucune personne citée dans ces titres qui manque à notre liste. Une page qui répond sans qu'on sache plus la lire est signalée comme un problème de lecture, pas de réseau. Aucun chiffre de sondage ne change.

**DONNÉES — Treize lignes de candidats reçoivent leur date et leur source.** Les treize lignes qui citaient l'article de recensement de LCP, dont onze n'avaient aucune date, portent désormais une date sourcée et vérifiée : Nathalie Arthaud (8 décembre 2025, BFM TV), Nicolas Dupont-Aignan (8 mars 2025, Le Figaro), Florian Philippot (9 mai 2026, BFM TV), François Asselineau (21 mars 2026, L'Opinion), Clara Egger (20 avril 2026, L'Opinion), Antoine Mikolajczak (27 juin 2026, La République du Centre), Francis Lalanne (19 août 2026, CNEWS), Marine Tondelier (22 octobre 2025, Le Figaro), Clémentine Autain (14 juin 2025, La Tribune Dimanche), Benjamin Lucas (14 mai 2026, Le Monde), Gérald Darmanin (17 août 2026, Le Figaro) et Sarah Knafo (9 mai 2026, Le Journal du Dimanche). Chaque lien a été ouvert et sa phrase de date relue avant écriture ; les pages qui bloquent les robots ont été lues autrement ou remplacées par une source accessible. Deux changements de fond : Clémentine Autain, qui a renoncé le 11 juillet 2026 à sa candidature de primaire, passe du statut sous condition au statut retiré, comme Benjamin Lucas, retiré pour la même raison. Dominique de Villepin reste sans date, faute d'avoir déclaré une candidature : le fait daté qui fonde son statut est en commentaire (franceinfo, 29 septembre 2026). Neuf lignes restent sans date, toutes hors candidature déclarée, et la page le dit avec un décompte calculé et non plus figé. Aucun chiffre de sondage ne change.

## 12 octobre 2026

**DONNÉES — Gilles Platret entre dans la liste des candidats.** Gilles Platret, 53 ans, maire divers droite de Chalon-sur-Saône depuis 2014 et conseiller régional de Bourgogne-Franche-Comté, a lancé le 8 octobre 2026 au soir, lors de la réunion publique « Parlons de la France » à Chalon-sur-Saône, une démarche qui doit le conduire à être candidat. Ce soir-là, il n'a pas prononcé le mot « candidat » (« ce que je viens de dire ce soir, c'est que je lançais le chemin ») ; son communiqué du lendemain parle d'« une démarche qui doit le conduire à être candidat », et la presse retient une candidature annoncée. La ligne le classe en candidature déclarée, la nuance figure dans son commentaire. Ancien vice-président des Républicains jusqu'en 2023, il siège parmi les divers droite depuis 2024. Il lui reste à réunir les 500 parrainages d'élus : il annonce un tour de France. Sources : BFM TV (09/10/2026), France 3 Bourgogne-Franche-Comté (09/10/2026), CNEWS (10/10/2026). Aucun chiffre de sondage ne change, et aucun sondage publié à ce jour ne teste son nom.

## 11 octobre 2026

**DONNÉES — Raphaël Glucksmann remporte la primaire sociale-démocrate et devient candidat.** Élu dès le premier tour le 11 octobre 2026 avec 66 % des voix (79 613 voix sur les 120 307 votants annoncés par la commission d'organisation, pour 140 282 inscrits), il passe du statut conditionnel au statut déclaré : la condition de la primaire est remplie. Les quatre autres candidats de la primaire, Olivier Faure, Ségolène Royal, Emmanuel Maurel et Jérôme Guedj, passent au statut de soutien, chacun avec la déclaration qui le documente. Le contrôle de cohérence est net : les comptes officiels des cinq candidats totalisent exactement les 120 307 votants recensés. Sources : BFM TV (11/10/2026) et La Tribune (11/10/2026). La date de contrôle de la liste passe au 11 octobre 2026. Aucun chiffre de sondage ne change.

## 1er octobre 2026

**PRÉSENTATION — Le tableau par semaine dit quel scénario il suit.** Le tableau « Évolution, semaine par semaine » suit la liste de noms que les questionnaires les plus récents testent : un nom que cette liste ne teste plus en sortait sans explication — Édouard Philippe le 30 septembre, quand un sondage YouGov a porté la liste sans lui à 11 enquêtes contre 10 pour la liste avec lui. Le titre du tableau nomme désormais le scénario retenu, une ligne « hors scénario aujourd'hui » affiche la valeur toutes listes des noms absents — limitée aux candidatures déclarées, recoupées avec data/candidats2027.json — et une égalité stricte entre deux listes est départagée par le relevé précédent, non par l'ordre interne des données. Aucun chiffre ne change.

## 22 septembre 2026

**Correction — La date du premier tour de la primaire était fausse d'un jour.**
La page annonçait la primaire socialiste les 10 et 11 octobre. Deux sources nationales, La Croix du 26 août et La Dépêche du 16 septembre, donnent les 9-10 et 16-17 octobre : le premier tour se tient les 9 et 10. La date était fausse aux deux endroits où elle figurait, dans le commentaire d'une candidature et dans la section de méthode ; les deux sont corrigés. Aucun autre chiffre ne change.

**Correction — Deux candidatures de la liste ne correspondaient plus à la source.**
Philippe Brun et Fabien Verdier étaient donnés candidats à la primaire socialiste. Le premier a été suspendu par le Parti socialiste et écarté de la primaire ; le second n'a pas réuni assez de parrainages et a été écarté également. Les deux lignes passent au statut retiré, avec leur situation en commentaire et une source datée. Leur date de déclaration reste dans l'histoire de la liste : ce qui a changé est leur situation, pas leur parcours.

**Correction — La collecte des sondages accepte la nouvelle forme du jeu de données amont.**
Le jeu de données de Mieux Voter rangeait la liste des sondages à la racine du fichier ; il la range désormais sous une clé « polls », à côté de la source et des hypothèses. La collecte lisait le document entier comme une liste : l'agrégation a échoué un passage, et la page des candidats a cessé d'être réécrite sans que rien ne le signale. La collecte accepte maintenant les deux formes, et écarte en le disant toute entrée inexploitable. Les chiffres publiés n'ont pas changé.

**Présentation — La page des candidats affiche sa date de régénération.**
L'accueil et l'agrégation portaient déjà la date de leur dernière régénération ; la page des candidats était la seule à ne pas dire sa fraîcheur. Elle l'affiche désormais, et la date s'écrit toute seule à chaque passage, depuis le même horodatage que les autres pages.

**Présentation — Les descriptions des pages sont bornées.**
Sept pages déclarent leur description aux moteurs de recherche. Six passaient par chance sous la limite d'affichage, et celle du rétro-test 2017 la dépassait. Les descriptions sont désormais ramenées sous la limite, en coupant de préférence à la fin d'une phrase. Modification de forme uniquement : aucun chiffre ni texte de page ne change.


## 21 septembre 2026

**Nouveauté — La liste des candidatures est contrôlée chaque semaine.**
Cette liste est tenue à la main, et rien ne surveillait ses sources. Une vérification hebdomadaire contrôle désormais la page de référence citée par le fichier, sa date de mise à jour et les noms qu'elle cite, et ne parle que si quelque chose a bougé. Elle ne modifie jamais la liste : elle signale, l'auteur tranche. La page affiche la date de ce contrôle, qui avance d'elle même chaque semaine quand rien n'a changé.

## 20 septembre 2026

**Nouveauté — Un second rétro-test, sur la campagne 2017.**
Le rétro-test 2022 mesurait la méthode sur la campagne qui avait servi à la régler. La même méthode est rejouée sur la campagne 2017, qu'elle n'a pas vue : 91 dates d'enquête reconstruites depuis la liste de sondages de Wikipédia (CC BY-SA), résultats officiels du ministère de l'Intérieur en Licence Ouverte, recoupés sur deux sources. À J-132, l'erreur moyenne est de 3,81 points, contre 3,83 pour 2022 au même horizon : la méthode tient. Le classement, lui, ne tient pas à cette distance, puisque le top 2 annoncé est François Fillon puis Emmanuel Macron, alors que les qualifiés furent Emmanuel Macron et Marine Le Pen. À J-10, l'erreur tombe à 1,26 point et le bon couple est retrouvé. À l'horizon où cet observatoire publie, l'équivalent de J-215, la page n'aurait rien affiché : 31 enquêtes dans la fenêtre, mais 2 seulement dans le champ de candidatures le plus testé, sous le seuil de trois enquêtes. Cette fragilité était annoncée, elle est désormais mesurée.

## 17 septembre 2026

**Correction — Le rétro-test ne dit plus ce que les données ne montrent pas.**
Une phrase du rétro-test annonçait « à l'échéance du », suivie d'une date vide, qu'aucun scénario n'atteignait trois enquêtes — la page serait donc restée vide. Vérification faite : les six échéances testées disposent de dix à douze enquêtes chacune, aucune n'a jamais manqué de matière. La phrase affirmait un cas qui ne s'est pas produit, à cause d'un gabarit qui gardait la formule même quand la liste des échéances concernées était vide. Elle dit maintenant ce que les données montrent, et rappelle que la fragilité reste entière : sur une campagne plus pauvre en sondages, le seuil de trois enquêtes ne serait pas atteint et l'agrégation se tairait.

**Présentation — Les six pages déclarent leur auteur, leur éditeur et leur date.**
Les six pages de l'observatoire ne portaient aucune donnée structurée : un moteur de réponse ne pouvait ni identifier qui écrit, ni dater la page, ni la rattacher au site. Chacune déclare désormais son auteur (Christophe Wiest), l'éditeur (Flying Kujira), la date de dernière modification et sa place dans le site. Deux pages qui n'avaient aucune description — Veille législative et Rétro-test 2022 — en ont une. L'observatoire est également mesuré à partir d'aujourd'hui : son audience était jusqu'ici invisible. Modification de forme uniquement : aucun chiffre ne change.

## 16 septembre 2026

**Présentation — Balises canoniques sur les six pages de l'observatoire.**
Les six pages de l'observatoire ne déclaraient aucune adresse canonique. Comme le serveur sert aussi bien /observatoire/ que /observatoire/index.html, les deux répondaient 200 avec le même contenu sans que rien n'indique à Google laquelle retenir : c'est l'une des causes de la ligne « Page en double sans URL canonique sélectionnée par l'utilisateur » du rapport d'indexation. Chaque page porte désormais, dans son en-tête, une canonique qui pointe vers sa propre adresse. Modification de forme uniquement : aucun chiffre, aucun texte de page n'a changé.

**Correction — Total des intentions : 100 % au lieu de 100,1 %.**
La page Agrégation annonçait « Total des intentions affichées : 100,1 % ». Le calcul additionnait les dix intentions telles qu'elles sont affichées, c'est-à-dire déjà arrondies au dixième : ces arrondis ne se compensaient pas et ajoutaient +0,099 point à la somme. Le total porte désormais sur les moyennes non arrondies, qui valent exactement 100,0000 %. Chaque ligne restant arrondie pour la lecture, leur somme peut s'écarter d'un dixième du total : la page le précise, et le libellé devient « Total des intentions », puisqu'il ne s'agit plus de la somme des valeurs affichées.

**Correction — Veille législative : la page dit maintenant pourquoi elle s'arrête au 21 juillet.**
La page affichait « période couverte : 20/11/2024 → 21/07/2026 » sans un mot d'explication. Un lecteur
de septembre pouvait y voir une veille en panne. Vérification faite le 16/09 : le fichier des scrutins
publié par l'Assemblée nationale a été réédité le matin même, et il est identique, octet pour octet, à
celui de la veille — la source n'a rien de plus récent à offrir. Le Parlement ne siège pas : la session
ordinaire 2025-2026 s'est achevée le 21 juillet 2026, le gouvernement a renoncé à convoquer une session
extraordinaire en septembre, et la session ordinaire 2026-2027 ouvre le 1er octobre 2026
(*Le Monde*, 3 septembre 2026). La page porte désormais un bandeau d'état qui affiche la date du dernier
scrutin publié, le nombre de jours écoulés et cette explication, avec sa source. Le bandeau se met à
jour tout seul, et disparaîtra quand les scrutins reprendront. Les commissions peuvent siéger hors
session, mais leurs travaux ne donnent pas lieu à des scrutins publics : la page le précise, pour que
l'absence de scrutin ne se confonde pas avec une absence de travail parlementaire.

**Correction — « Période couverte » : la faire finir au dernier contrôle de la source.**
La période couverte s'arrêtait à la date du dernier vote (21/07/2026), ce qui laissait croire que rien
n'avait été vérifié depuis juillet. Elle s'arrête désormais à la date du dernier contrôle réel de la
source, contrôlée aujourd'hui : « 20/11/2024 → 16/09/2026 ». La date employée est celle du cache
réellement téléchargé, pas celle du jour — si le cache a moins de 24 heures, la source n'est pas
re-téléchargée et annoncer un contrôle du jour serait faux. La date du dernier scrutin publié reste
affichée dans le bandeau d'état : quand le Parlement ne siège pas, les deux dates ne coïncident pas,
et la page le dit explicitement.

**Correction — La veille législative ne se publiait plus depuis la migration du site vers le VPS B.**
La tâche hebdomadaire ne lançait que le générateur. Depuis que le site statique et son conteneur vivent
sur le VPS B, générer ne publie plus rien : la page se régénérait ici et n'atteignait le serveur que si
le cron quotidien passait derrière. La tâche exécute maintenant un script dédié
(`veille_legislative_hebdo.sh`) qui génère, publie vers le VPS B et vérifie l'URL publique — l'état de
la page se contrôle sur ce que voit le lecteur, plus sur un port local.

## 15 septembre 2026

**Sources — Relevé des sources : aucun nouveau sondage depuis le 10 septembre.**
Les deux sources ont été vérifiées le 15/09, dans leurs dépôts et dans leurs fichiers de workflow. La
compilation des sondages compte toujours 233 enquêtes, la plus récente datant du 10/09 (OpinionWay) :
cinq jours sans nouveau terrain, et la semaine du 14/09 n'a encore rien produit. L'automatisation
quotidienne de la source a bien tourné et n'a rien trouvé. Sa prévision bayésienne est recalculée
chaque jour, mais son terrain s'arrête au 10/09 : elle ne bouge donc pas. La page n'est pas figée par
une panne, elle l'est par le calendrier politique. Le relevé complet — déclencheurs, cadence, licence —
est dans `docs/sources-et-periodicite.md`.

**Nouveauté — Page « Veille législative » : ce que le Parlement vote.**
Une nouvelle page suit les textes de loi du périmètre technopolitique — numérique, intelligence
artificielle, données, surveillance, cybersécurité, médias — dans la législature en cours. Les scrutins
publics de l'Assemblée nationale sont regroupés par texte de loi, avec leur vote final et le détail de
chaque scrutin. 6 textes et 99 scrutins retenus, dont 92 tenus en 2026 ; les textes de la législature
précédente (loi SREN, majorité numérique) restent listés en référence.

**Chiffres — Vote par groupe politique sur chaque texte, chaque député compté.**
Chaque texte porte la ventilation du vote par groupe : position, voix pour, contre, abstentions,
non-votants et absents — la somme égale l'effectif du groupe, vérifié sur les 72 lignes publiées. La
barre de répartition est tracée sur l'effectif et non sur les seuls votants : sur le vote du 21 juillet
2026, le Rassemblement national compte 17 participants sur 122 membres et 105 absents, ce que la barre
rend visible. Noms et couleurs des groupes : référentiel officiel de l'Assemblée.

**Correction — Position des groupes recalculée : le champ de l'Assemblée contredit ses propres décomptes.**
Le champ « position majoritaire » publié par l'Assemblée donne le groupe Écologiste et Social « contre »
avec 19 voix pour, 7 contre et 7 abstentions, là où sa propre page affiche « Pour » ; le Rassemblement
national y est donné « contre » avec 2 contre pour 14 abstentions. La position affichée est donc
recalculée à partir des voix exprimées de chaque groupe, et le motif est écrit sur la page.

**Nouveauté — Compte à rebours du premier tour, thème clair/sombre.**
La page d'accueil affiche un chrono en temps réel jusqu'au 18 avril 2027 à 20 h (fermeture des
bureaux), la page Agrégation un rappel compact « J−n ». Dates du scrutin au format français
(jj/mm/aaaa) partout.

**Correction — Prévision bayésienne : cache conservé en cas d'indisponibilité de la source.**
La fonction de téléchargement (`_get_json`) avait disparu du générateur, ce qui affichait
« indisponible » en permanence. Rétablie, et si la source externe ne répond plus, la page garde les
dernières données avec leur date de mise à jour, au lieu de disparaître.

**Présentation — Textes élargis à la pleine largeur des cartes.**
Les phrases introductives de section (comparaison bayésienne, méthode, journal, rétro-test) ne sont
plus contraintes à 36 caractères par ligne : elles occupent la carte, les notes techniques et les
légendes restent étroites.

**Présentation — Schéma du workflow zoomable.**
Sur la page Workflow, un clic sur le schéma l'ouvre en plein écran : molette pour zoomer, glisser
pour se déplacer, Échap pour fermer.

**Données — Blocs politiques alignés sur la nomenclature officielle.**
Les candidats sont classés selon les nuances politiques du ministère de l'Intérieur (extrême gauche,
gauche, centre, droite, extrême droite). La France insoumise passe à l'extrême gauche, les écologistes
rejoignent la gauche, les souverainistes sont répartis entre extrême droite et divers.

**Nouveauté — Page « Workflow » : comment le site se fabrique.**
Un schéma d'architecture, ses légendes et les réglages du rétro-test, intégrés au design du site
(thème clair/sombre, navigation commune). La page est générée par `workflow.py` (versionné),
le schéma utilise la palette de couleurs du site et bascule avec le thème.

---

## 14 septembre 2026

**Chiffres — Fenêtre de sélection portée à 90 jours, effets de maison corrigés.**
Deux réglages mesurés sur la campagne 2022 et retenus parce qu'ils réduisent l'erreur : la fenêtre
passe de 60 à 90 jours (elle supprime l'échéance de septembre 2021 où la page ne publiait rien) et
chaque institut est corrigé de son écart moyen au consensus des autres. Erreur moyenne sur six
échéances : 3,19 → 3,11 point. À J−132 seule, elle reste de 3,8 points — le gain est réel mais faible,
et le dire fait partie du résultat.

**Chiffres — Dates du scrutin fixées et vérifiées.**
Premier tour le dimanche 18 avril 2027, second tour le dimanche 2 mai 2027 (Conseil des ministres du
1er juillet 2026). La page affiche l'échéance et se suspend automatiquement la veille et le jour du
vote, conformément à l'article 11 de la loi du 19 juillet 1977.

**Nouveauté — Page « Les candidats » et section « Qui sera sur le bulletin ? ».**
Trente-huit personnes recensées, chaque ligne portant sa source et sa date de vérification ; un retrait
reste affiché, barré. S'y ajoute une mesure, et non un modèle : la part des questionnaires publiés qui
testent réellement chaque nom. Résultat vérifiable — une seule paire de noms se partage un même siège
sans jamais se croiser, Marine Le Pen et Jordan Bardella, avec une bascule complète entre mars et
septembre 2026.

**Texte — Vocabulaire de source clarifié.**
Les colonnes qui attribuaient les chiffres à « notre agrégation » disent maintenant d'où vient la
matière : « MieuxVoter » pour la compilation des sondages, « Estimation MieuxVoter » et « Prévision
bayésienne » dans le rétro-test. La compilation est leur, la moyenne pondérée est calculée ici.

**Texte — Section « À lire avant de citer un chiffre ».**
Ce qui peut être cité, sous quelle forme, et ce qui serait faux. Une moyenne de sondages n'est pas un
sondage, et une probabilité de second tour n'est pas une intention de vote.

**Présentation — Thème clair et sombre, lecture sur téléphone et tablette.**
Les quatre pages adoptent le thème du site, avec mémorisation du choix. Contrastes vérifiés dans les
deux thèmes : aucun texte sous le seuil AA. Sur téléphone, l'en-tête tient sur une ligne, les tableaux
se transforment en fiches et la mesure de lecture passe de 88 à 70 signes par ligne.

---

## Comment écrire une entrée

1. **Un fait par entrée.** Titre au fait (« Fenêtre portée à 90 jours »), pas d'intention
   (« amélioration de la méthode »). Le texte dit ce qui change, de combien, et à quelle condition.
2. **Le chiffre avant l'adjectif.** « 3,19 → 3,11 point », pas « nettement meilleur ».
3. **Ce qui n'a pas marché se date aussi.** Un réglage écarté, une optimisation sans gain, une source
   écartée faute de licence : c'est une information, pas un aveu.
4. **Deux endroits, une seule rédaction.** Écrire l'entrée dans `content/observatoire.json`, puis la
   recopier ici. La page se régénère seule (`python3 generate.py`) ; ce fichier, non.
5. **Nature de l'entrée** : `chiffres`, `texte`, `présentation`, `nouveauté` — la pastille affichée sur
   le site en dérive.
