# Présidentielle 2027 — observatoire des sondages

Trois pages statiques publiées sous **https://dileviathan.fr/observatoire** (et testées sur
`dileviathan.fr/observatoire` (public depuis le 14/09/2026 ; aussi servi sur
`dileviathan.fr/observatoire` ; une copie de relecture reste servie sur
`dev.dileviathan.fr/observatoire`, derrière mot de passe et en `noindex`).
Aucune n'est marquée `noindex` : elles sont destinées à l'indexation. Les deux premières sont
régénérées **chaque jour
à 18:00** par cron ; la troisième est le rétro-test 2022, recalculable à volonté.

| URL | Contenu | Fichier généré |
|---|---|---|
| `/observatoire` | **Landing** : promesse, mouvements 7 j, évolution 8 semaines, tendance toutes listes, comparaison bayésienne, validation, principes, méthode, données, limites | `site/index.html` |
| `/observatoire/sondages/` | **Agrégation** : tête de course, KPI, tableau par candidat, évolution hebdo, comparaison bayésienne, validation, méthode détaillée, limites | `site/sondages/index.html` |
| `/observatoire/backtest/` | **Rétro-test 2022** : la méthode rejouée sur la campagne 2022, erreur par échéance, détail candidat par candidat, sensibilité au réglage | `site/backtest/index.html` |

## Dépôt, licence et régénération

Code publié sous **licence MIT** (voir `LICENSE`), sources tierces citées à la fin de ce fichier.
Les données téléchargées (~900 Ko chez MieuxVoter) et les pages générées ne sont **pas** versionnées :
elles se rechargent. Pour tout reproduire :

```bash
python3 generate.py        # télécharge la source si le cache a plus de 12 h, agrège, écrit site/
python3 backtest2022.py    # rejoue la campagne 2022, écrit data/backtest2022.json + site/backtest/
python3 candidats.py       # page des candidats + section « qui sera sur le bulletin »
python3 digest.py          # le message du cron (aperçu)
```

### Couche locale d'import

Quand la compilation amont prend du retard, les enquêtes publiées entre-temps sont extraites des
notices de la Commission des sondages et stockées dans `data/polls_importes.json`. `generate.py`
fusionne cette couche au flux amont à chaque rendu :

- la compilation **gagne toujours** : une enquête déjà présente chez elle n'est jamais doublée.
  L'identité d'un tableau se lit sur l'institut, les dates de terrain et **l'ensemble des
  candidats testés** — jamais sur le `poll_id` ni sur le numéro d'hypothèse, que les deux
  producteurs numérotent différemment (et que l'amont partage parfois entre plusieurs tableaux) ;
- une enquête publiée plus tard par l'amont **écarte automatiquement** la nôtre : l'apport disparaît
  sans intervention ;
- les enquêtes importées portent † dans le tableau des sondages, et la page dit qui a produit quoi ;
- pour revenir strictement à l'amont : `OBS_SANS_IMPORT=1 python3 generate.py`.

`integrer_tables.py` construit cette couche depuis les tableaux extraits (JSON dans
`cache/sondages/`) : il refuse une table dont la somme s'écarte de 100, qui compte moins de six
candidats, ou qui cite un nom absent de `candidats.csv`.

Aucune dépendance : ni `pip install`, ni build. Les textes rédigés vivent dans
`content/observatoire.json` (journal des mises à jour inclus) ; les chiffres ne sont jamais saisis
à la main — voir `CHANGELOG.md` pour la règle.

**Pages publiées** : <https://dileviathan.fr/observatoire/>

## Sourcing : une source pour les chiffres, des couches séparées pour le reste

**Règle** : les intentions de vote viennent d'**une seule** compilation licite, complétée le cas
échéant par notre extraction des notices officielles — jamais par un second jeu de sondages
concurrent. Les deux apports sont fusionnés sans doublon (institut + dates de terrain + ensemble des
candidats testés), et la compilation reste prioritaire : voir « Couche locale d'import » ci-dessous.
Les autres sources sont des **couches
séparées et étiquetées**, jamais additionnées.

| Source | Nature | Licence | Usage |
|---|---|---|---|
| [MieuxVoter/presidentielle2027](https://github.com/MieuxVoter/presidentielle2027) | compilation de sondages (CSV + JSON), 233 enquêtes | **MIT** | source unique des intentions 2027 |
| [whyalwaysrose/presidentielle-2027](https://github.com/whyalwaysrose/presidentielle-2027) | **prévision bayésienne** (80 000 simulations, même source de sondages) | MIT | section « Comparaison » : probabilités, intervalles, duels — jamais fusionnée avec nos chiffres |
| [Bkolenc/sondages_presidentielle2022_ebra](https://github.com/Bkolenc/sondages_presidentielle2022_ebra) | sondages de la campagne 2022 (264 hypothèses de 1er tour, notices liées à la Commission des sondages) | MIT | **rétro-test** de notre méthode |
| [Résultats officiels du 1er tour 2022 — ministère de l'Intérieur](https://www.archives-resultats-elections.interieur.gouv.fr/resultats/presidentielle-2022/FE.php) | 12 candidats, 35 132 947 suffrages exprimés (France entière) | source publique officielle | référence du rétro-test : 12/12 scores vérifiés le 14/09/2026, recoupés avec Wikipédia FR (CC BY-SA) |
| [nsppolls/nsppolls](https://github.com/nsppolls/nsppolls) | référence académique des sondages FR | **aucune licence** | **non utilisée** : accord écrit nécessaire |
| [Commission des sondages](https://www.commission-des-sondages.fr/notices/) | notices officielles de chaque sondage publié | source publique | contrôle d'exhaustivité (manuel) |
| data.gouv.fr | recherche « sondages politiques » | — | **aucun jeu de données trouvé** (API, 14/09/2026) |

> **Retiré le 14/09/2026** : le panneau « marchés de prédiction » (Polymarket) a été supprimé des deux
> pages sur décision de l'auteur. Le générateur qui le produisait est conservé dans
> `archive/generate_avec_polymarket.py` ; le cache `data/markets.json` a été supprimé.

## Ce que ce n'est pas

- **Pas un modèle de prévision** : aucune probabilité de victoire calculée, aucun report de voix,
  aucune participation, aucune dynamique de campagne.
- Les **effets de maison ne sont pas corrigés** (chaque institut garde sa tendance).
- Les sondages testant **d'autres listes de candidats** ne sont pas comptés dans le tableau principal.
- L'intervalle publié est celui de la **moyenne** (plancheré à ±1 point), **pas un intervalle de
  prévision** : le rétro-test 2022 le confirme (voir plus bas).

## Méthode

```
poids w = exp(−ln2 × âge_jours / 30) × √(échantillon / 1000)
moyenne = Σ(w·x) / Σw
IC 95 % = max( 1,96 × σ_pondéré / √n_eff , 1 point )        n_eff = (Σw)² / Σw²
```

- **Bulletin de référence verrouillé sur H170 (décision d'auteur du 18/12/2026).** La liste publiée
  (H113, 11 noms) moyennait une candidate retirée — Marine Tondelier a renoncé le 30/11/2026 au profit
  de Jean-Luc Mélenchon — qui pesait encore 2,3 % du bulletin. Ses entrants, tous déclarés (Attal,
  Villepin, Riner, Polony), pesaient 5,2 % (somme du noyau 94,8 %) : au-delà de 5 %, ils relèvent du
  noyau moyenné. Plus aucune enquête ne testait H113 après le 11/12 : les quatre tables IFOP du
  14-16/12 sont à 14 noms sans Tondelier (`H170`) ou réduites à 8-10 noms. `SCENARIO_FORCE` porte
  désormais les **14 noms de H170** — les onze de H113 moins Tondelier, plus Gabriel Attal, Dominique
  de Villepin, Teddy Riner et Natacha Polony ; `ENTRANTS_SCENARIO` est réduit à **Marine Tondelier**
  seule (ELABE et IFOP la testaient encore le 11/12, à 1,5 %) et Karim Bouamrane en sort (retiré le
  03/12). Mesure : **4 enquêtes agrégées** (Ipsos BVA 3/12, IFOP 9/12, ELABE 11/12, IFOP 16/12),
  **3 instituts**, terrain du **3 au 16/12**, noyau à **98,4 %**. La série hebdomadaire repart au
  3/12 : Δ28 « — » pendant un mois, J-14 à une enquête. Déplacement des niveaux (Philippe 9,4 → 6,9 ;
  Lisnard 11,3 → 15,0 ; Retailleau 4,2 → 2,6) : ce n'est **pas** un effet de questionnaire — sur les
  trois mêmes enquêtes du 3 au 11/12, H113 donne Philippe 7,1 et Lisnard 14,7 — mais l'inertie de
  l'agrégat publié, qui mêlait encore 32 enquêtes depuis le 10/09.
- **Bulletin de référence verrouillé (décision d'auteur du 05/12/2026, remplacée le 18/12/2026 par
  H170).** La règle automatique — la
  liste **testée le plus récemment** parmi celles qui comptent au moins 3 enquêtes sur 90 jours — a
  fait passer la page de H113 (11 noms, 22 enquêtes agrégées, 6 instituts) à H121 (9 noms, 3 enquêtes,
  2 instituts) le 02/12/2026. Le bulletin publié plaçait alors Édouard Philippe à 17,6 %, un niveau
  qui n'existe que dans les questionnaires **sans** David Lisnard : dès qu'il y figure, Philippe tombe
  à 8-10 et Lisnard prend 15 à 16,5 (IFOP, 27-30/11). Le scénario avait donc été **fixé à la main**
  sur les 11 noms de H113 (`SCENARIO_FORCE`), passés à `aggregate()` via `scenario_sign` : une bascule
  de bulletin est une décision d'auteur datée, pas un effet de fraîcheur. Mesure : **26 enquêtes
  agrégées** (3 avant), **7 instituts** (2), dernière enquête au **30/11** (26/11), noyau à
  **95,7 %** ; la série hebdomadaire redevient calculable (elle affichait 0,0 sur sept jours et « — »
  sur 28). Contre le relevé du 01/12 : Philippe 11,6 → 10,6, Lisnard 8,8 → 9,6, Marine Le Pen
  32,6 → 32,4, tout autre écart ≤ 0,5 point — mouvement de quatre jours, pas effet de questionnaire.
  **Agrégation** : 180 jours du même scénario ; **publication** : au moins 3 sondages.
  Pour revenir à la sélection automatique, retirer `scenario_sign` et `scenario_label` de l'appel à
  `aggregate()` dans `main()` et remettre à jour le texte de méthode (`t_meth_2`).
- **Noyau et entrants déclarés** (`core_mode`, depuis le 26/11/2026). Les instituts testent rarement
  deux fois la même liste au nom près : exiger l'égalité exacte de signature figeait la page sur
  H113 (11 noms), alors que les questionnaires de novembre ajoutaient Gabriel Attal, Dominique de
  Villepin et Teddy Riner — tous trois déclarés. Une enquête est donc **admise** dans l'agrégation si
  elle contient tout le noyau et n'ajoute **que** des noms de `ENTRANTS_SCENARIO` ; les noms du
  noyau seuls sont moyennés. Mesure au 26/11/2026 : 7 enquêtes sur la liste exacte, **16 agrégées**
  (9 avec un ou plusieurs entrants), dernière enquête du **19/11** au lieu du 17 ; le noyau totalise
  **97,4 %** au lieu de 100, la différence étant la part des entrants. Effet sur les niveaux :
  Édouard Philippe 12,8 → 11,6, Bruno Retailleau 5,4 → 5,0, les autres sous 0,4 point. Les entrants
  ne sont **pas** moyennés : leurs niveaux sont rendus enquête par enquête (« Les entrants sur les
  questionnaires récents »), une fourchette signalant qu'une même enquête publie plusieurs tableaux.
  Un questionnaire à 16-18 noms (Ruffin, Hollande, Polony…) reste dehors : sa dilution n'a plus la
  même ampleur. La série hebdomadaire est recalculée avec la même règle, et son total de noyau passe
  de 99,7 % (22/10) à 97,4 % (26/11) — la dérive est celle de la dilution, pas d'un mouvement.
- **Karim Bouamrane admis parmi les entrants (décision du 01/12/2026).** Le questionnaire OpinionWay
  du 26 novembre (terrain 25-26, 1 020 personnes, 15 noms) est bâti sur le noyau plus Gabriel Attal,
  Dominique de Villepin, Teddy Riner **et Karim Bouamrane** : déclaré depuis le 01/06/2026 et présent
  sur 8 enquêtes de premier tour en 90 jours (questionnaires de 13 à 15 noms), il manquait seul à la
  liste des entrants tolérés, et son absence excluait l'unique enquête fraîche. Mesure après ajout :
  **22 enquêtes agrégées** (7 sur la liste exacte) et dernière enquête au **26/11** au lieu du 19 ;
  noyau à **96,9 %** ; aucun niveau déplacé de plus de **0,2 point** (Lisnard 9,0 → 8,8, Mélenchon
  18,0 → 17,8, Tondelier 2,6 → 2,5). Natacha Polony reste alors dehors : ses questionnaires montent à 16 et
  18 noms, et son ajout ne rendrait qu'une enquête de plus en ramenant le noyau à 96,3 %.
- **Natacha Polony admise parmi les entrants (décision du 05/12/2026).** Elle figure sur 7 enquêtes de
  premier tour en 90 jours, jusqu'au 30/11, dans des questionnaires de 11 à 18 noms — dont la vague
  IFOP du 27-30/11 à 16 noms, la plus fraîche du corpus. Mesure après ajout : 24 → **26 enquêtes
  agrégées**, noyau de 96,5 à **95,7 %** (sa part), niveaux du noyau déplacés de 0,1 point au plus.
- **La ligne « hors scénario » lit la liste complète, pas le tableau tronqué.** `trend_movements`
  n'affiche que douze lignes ; Dominique de Villepin (2 %) en était coupé et n'apparaissait nulle
  part sur la page des sondages. Le rendu reçoit désormais la liste entière (`keep=None`) pour cette
  ligne, et n'en garde que six noms au maximum.
- **Correction des effets de maison** (`HOUSE_CORRECTION = True`) : l'écart moyen de chaque institut au
  consensus des autres est estimé par itérations, contracté vers zéro selon le nombre d'enquêtes, puis
  retranché avant agrégation. Gain mesuré : 0,04 pt à fenêtre égale — réel mais faible, parce que les
  plus grosses erreurs de 2022 étaient *partagées par tous les instituts* (Mélenchon −13,8).
- `weight_mode` rejoue la méthode à poids égaux ou avec la dernière enquête seule (rétro-test) ;
  `min_polls`, `scenario_window` et `house_correction` sont paramétrables.
- **Évolution hebdomadaire** : série **rétro-calculée** (J−56 → J−0), scénario verrouillé, coupe
  stricte à chaque point.
- **Tendance toutes listes** : moyenne par candidat sur tous les sondages de premier tour —
  indicateur de **direction** uniquement, niveaux non comparables au tableau principal. Un nom que
  les instituts testent sans qu'il soit candidat en est écarté, par la liste nommée
  `SANS_CANDIDATURE` de `generate.py` : c'est le cas de Jordan Bardella, variante du Rassemblement
  national dans les questionnaires alors que la candidature du parti est celle de Marine Le Pen,
  déclarée le 7 juillet 2026 — le laisser placerait en tête du tableau un nom absent du bulletin.
- **Archive quotidienne** : `data/history.jsonl`, une ligne par jour.
- **Comparaison bayésienne** : sortie de `whyalwaysrose/presidentielle-2027` (MIT) affichée en regard
  (médiane 1<sup>er</sup> tour, 90 %, P(2<sup>e</sup> tour), P(victoire), duels).

## Rétro-test 2022 — ce qu'il dit (14/09/2026)

Sondages 2022 (MIT) rejoués avec notre méthode, comparés au résultat officiel du 10 avril 2022.
La compilation s'arrête au **29/11/2021 (J−132)** : nous mesurons donc l'erreur à notre horizon actuel
(≈ J−215 pour 2027), pas dans la dernière ligne droite.

| Échéance | J− | Notre méthode | Poids égaux | Dernière enquête | Top 2 |
|---|---|---|---|---|---|
| 2021-07-01 | 283 | 2,81 | 2,81 | 2,64 | Le Pen / Macron |
| 2021-08-01 | 252 | 2,82 | 2,81 | 2,92 | Le Pen / Macron |
| 2021-09-01 | 221 | *couvert depuis* | — | 2,11 | *couvert depuis la fenêtre 90 j* |
| 2021-10-01 | 191 | 2,84 | 2,79 | 2,98 | Macron / Le Pen |
| 2021-11-01 | 160 | 3,81 | 3,76 | 3,98 | Macron / Le Pen |
| 2021-11-29 | 132 | **3,82** | 3,79 | 3,73 | Macron / Le Pen |

**Deux réglages mesurés et adoptés** (grilles complètes sur `/observatoire/backtest/`) :

| Fenêtre de sélection | Erreur moyenne | Couverture |
|---|---|---|
| 30 jours | 3,49 | 4/6 |
| 60 jours | 3,19 | 5/6 (trou en septembre 2021) |
| **90 jours (adopté)** | **3,11** | **6/6** |
| 120 jours | 3,10 | 6/6 |

| Effets de maison (fenêtre 90 j) | Erreur moyenne |
|---|---|
| sans correction | 3,15 |
| **avec correction (adoptée)** | **3,11** |

**Enseignements retenus :**

1. **Les deux finalistes étaient identifiés dès octobre 2021**, dans le bon ordre.
2. **La pondération par fraîcheur n'apporte rien** : 3,82 avec notre calcul, 3,79 à poids égaux,
   **3,73 avec la dernière enquête seule**. La demi-vie ne change presque rien (3,77–3,84). La valeur
   ajoutée de la page est la lisibilité, le scénario explicite et l'intervalle publié — pas le calcul.
3. **Les biais sont structurels** : à J−132, Mélenchon sous-estimé de **−13,8 points**, Zemmour
   surestimé de **+8,3**, Pécresse de **+5,1**, Hidalgo de **+3,8**. Un agrégateur de sondages ne
   corrige pas ces biais.
4. **Le champ de candidats est le premier facteur d'erreur** : les non-candidats (Bertrand,
   Montebourg, Philippot…) pesaient jusqu'à ~18 points du tableau en 2021, 2,2 au dernier point.
5. **Fragilité corrigée** : au 01/09/2021, aucun scénario n'atteignait trois enquêtes avec une
   fenêtre de 60 jours. La fenêtre de 90 jours couvre désormais les six échéances testées. C'est le seul
   réglage qui ait réellement amélioré la méthode.

### Comparaison bayésienne — après réglage

Depuis le passage à 90 jours, les deux lectures se rejoignent : Le Pen 34,0 % (nous) contre 33,8 %
(eux), Philippe 18,6 % contre 16,1 %, Mélenchon 15,5 % contre 15,7 %, Retailleau 8,3 % contre 8,3 %,
aucun écart supérieur à 0,3 point en dessous du quatrième. Notre décalage venait de notre réglage, pas
de leur modèle. Nos intervalles restent 11 fois plus étroits (2,0 points contre 22,9) : c'est la
différence qui subsiste.

## Fichiers

| Fichier | Rôle |
|---|---|
| `generate.py` | collecte, agrégation, série hebdo, comparaison bayésienne, rendu des deux pages |
| `backtest2022.py` | rétro-test 2022 : données, métriques, page dédiée |
| `digest.py` | message quotidien du cron |
| `data/polls.json` (12 h), `data/forecast_bayes.json` (6 h) | caches des sources externes |
| `data/summary.json`, `data/movements.json`, `data/backtest2022.json` | résultats machine |
| `data/history.jsonl` | archive quotidienne |
| `site/index.html`, `site/sondages/index.html`, `site/backtest/index.html` | pages générées |
| `nginx/default.conf` | conf nginx du conteneur (`absolute_redirect off`) |
| `archive/generate_avec_polymarket.py` | version du générateur avec le panneau marchés (retiré) |

## Périodicité des sources

Quand nos chiffres bougent dépend de quand bougent les sources. Relevé daté, à l'API GitHub :
[`docs/sources-et-periodicite.md`](docs/sources-et-periodicite.md) — cadence des dépôts, crons des
automatisations, rythme d'arrivée des sondages, rétro-tests publiés en face, et le point de licence qui
explique notre horizon.

En bref, au 14/09/2026 : la source des sondages contrôle les nouvelles enquêtes **chaque jour à 11:00**
(Paris) et publie une release **le dimanche** ; la prévision bayésienne citée se recalcule **chaque jour à
07:20**. Nos pages sont régénérées **le soir à 18:00**, après le contrôle quotidien de la source — un sondage validé à 11:00 est publié le jour même.

## Déploiement — comment ces pages sont servies

Le générateur écrit des fichiers statiques : aucune base de données, aucun serveur applicatif. Le
dossier `site/` est monté dans un conteneur nginx (`nginx:alpine`), lui-même placé derrière un
reverse proxy qui **conserve** le préfixe `/observatoire`.

```bash
# reproduire ce qui est publié, en local
python3 generate.py && python3 candidats.py && python3 backtest2022.py && \
python3 backtest2017.py && python3 veille_lois.py && python3 workflow.py
docker run -d --name observatoire -p 127.0.0.1:8090:80 \
  -v "$PWD/site:/usr/share/nginx/html/observatoire:ro" \
  -v "$PWD/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro" nginx:alpine
# puis http://127.0.0.1:8090/observatoire/
```

Deux réglages nginx ne sont pas cosmétiques : `absolute_redirect off` (sans quoi une redirection de
dossier perd le préfixe `/observatoire` et renvoie un 404) et `Cache-Control: no-cache` (les pages
changent tous les jours ; un lecteur bloqué sur la veille croit à un bug).

**Automatisation** : un cron quotidien régénère les trois séries de pages, puis vérifie que la page
locale répond 200. Sortie vide = silence, code de retour ≠ 0 = alerte. Le même passage envoie un
message de synthèse : dernières valeurs, mouvements sur 7 et 28 jours, état de la source.

**Publication** : au-delà de la QA ci-dessous, la page se **suspend d'elle-même** la veille et le jour
d'un scrutin — l'article 11 de la loi du 19 juillet 1977 interdit alors toute publication, diffusion
ou commentaire de sondage, et un avis remplace le contenu. La suspension se teste en simulant une date
de scrutin, sans attendre 2027.

## Version anglaise — `/en/observatoire/`

Les sept pages existent en anglais sous `/en/observatoire/` : accueil, Agrégation, Candidats,
Rétro-test 2022, Rétro-test 2017, Veille législative, Workflow. Le français reste la référence.

**La traduction se fait à la source, jamais par substitution sur le HTML produit** — les balises
coupent les phrases en morceaux, et toute substitution donne de l'anglais à trous. Trois mécanismes :
`m(français, anglais)` en tête de chaque fonction de rendu pour le texte de passage ; `i18n.py` pour
les libellés partagés et `workflow_i18n.py` pour la page technique (qui traduit les nœuds de texte du
schéma SVG, jamais les attributs) ; des champs `<champ>_en` dans les JSON pour la couche de données —
les 41 notices de candidature et les 3 sources de référence vivent dans `data/candidats2027.json`,
pas dans le gabarit.

**Ce qui reste en français est de la donnée, pas de la prose** : intitulés de textes de loi, objets de
scrutins et noms de groupes de l'Assemblée sur la page législative ; noms de partis sur l'accueil et
l'Agrégation. Les traduire serait falsifier la source. Restes mesurés page par page sur les fichiers
publiés : 1 / 5 / 4 / 0 / 2 / 42 / 0 blocs français.

**Deux formes de chemin, et pas une.** `lien(chemin, lang)` attend un chemin **relatif à la racine de
l'observatoire** (`/workflow/`) et préfixe lui-même la base de la langue ; `url_page(chemin, lang)`
attend l'**adresse complète** (`/observatoire/workflow/`) et sert aux métadonnées (`og:url`, `@id` du
JSON-LD). Les tables `TITRES_COURTS` et `PAGES_LD` sont indexées par l'adresse complète. Confondre les
deux publie une canonique `…/observatoire/observatoire/workflow/` sans qu'aucune erreur ne s'affiche :
la vérifier sur l'URL servie, page par page.

**Le sélecteur FR | EN** vit dans `barre_droite()` avec le bouton de thème, au bord droit de la barre :
deux commandes de lecture, hors navigation. Sans JavaScript — deux liens, `aria-current="true"` sur la
langue courante, `hreflang` sur l'autre. Une page dont la traduction n'existe pas encore garde un
libellé **inerte** plutôt qu'un lien mort ; c'est l'ensemble `PAGES_EN` qui en décide.

**La route publique de l'anglais n'est pas un fichier, c'est une règle de proxy.** Le conteneur sert
`site/` sous `/observatoire/`, donc les pages anglaises y sont à `/observatoire/en/observatoire/` ;
l'adresse canonique `/en/observatoire/` demande une règle de reverse proxy (priorité au-dessus du
routeur du site, réécriture vers le chemin interne). Elle relève de l'infrastructure, pas de ce dépôt :
sans elle, `/en/*` tombe sur l'application Next.js et répond 404.

**Le complément de navigation est bilingue.** Le générateur n'émet que l'entrée « Rétro-test 2022 »,
et deux pages omettent leur propre entrée : `scripts/injecter_nav_dev.py` ajoute celle de 2017 au
moment de la publication. Il repère son ancre **par adresse** (le menu anglais n'écrit pas les mêmes
mots) et lit la langue **sur le chemin du fichier**, jamais sur le contenu — une page anglaise
contient aussi des adresses françaises, c'est le sélecteur, et chercher un motif français y insérait
le lien français.

## Veille législative — les lois votées (2 novembre 2026)

La page `/observatoire/lois/` remplace l'ancienne veille restreinte au numérique, qui suivait 7 textes.
Elle suit **244 textes** et **9 260 scrutins publics** de la 17e législature, du 14 octobre 2024 au
30 octobre 2026, dont 187 textes ayant fait l'objet d'un vote sur l'ensemble (182 adoptés, 5 rejetés).

**Ce que porte chaque carte.** Le vote sur l'ensemble quand il existe ; à défaut, le dernier scrutin
voté. La ventilation par groupe politique : position dominante, pour, contre, abstentions, non-votants,
absents, effectif, et une barre de répartition. Puis la liste complète des scrutins du texte — date,
objet, sort, décompte — chaque objet renvoyant à la page officielle du scrutin.

**Deux règles de calcul qui ne sont pas négociables.**

- « Position dominante » est recalculée depuis les décomptes nominatifs, jamais reprise du champ
  `positionMajoritaire` publié par l'Assemblée, qui contredit ses propres chiffres (vérifié sur le
  scrutin 8431 : groupe Écologiste et Social donné « contre » avec 19 voix pour).
- La somme des voix des groupes égale la synthèse officielle du scrutin : contrôlé sur 227 votes sur
  227 lors de la construction.

**Classement par scrutin, pas par texte.** Un titre de loi ne dit pas ce que ses amendements touchent :
le projet de loi de finances pour 2027 contient un amendement créant une taxe sur les flux de données
numériques. Chaque scrutin est donc classé d'après le **dispositif officiel de son amendement**, lu sur
assemblee-nationale.fr ; à défaut seulement, d'après le titre du texte. La grille compte 13 thèmes et
62 sujets. Sur un dispositif, seules les expressions du domaine sont employées : le vocabulaire de
titre — où « données », « région » ou « mer » désignent vraiment le sujet dans un intitulé de six
lignes — produit du bruit sur 2 500 caractères de droit, et y faisait entrer des textes sur la
restitution de biens culturels.

**Notices.** Chaque vote mis en avant porte une notice de 1 à 3 phrases, rédigée à partir du seul
dispositif officiel, avec interdiction d'ajouter un chiffre, une date ou un nom absent de la source ;
le modèle doit répondre « VIDE » s'il ne peut pas dire ce que fait la mesure, et 12 textes sont dans ce
cas. Le résultat du vote est ajouté par le programme, pas par le modèle : il ne peut donc pas être
faux. Au 2 novembre 2026, 787 notices par scrutin existent ; un scrutin dont l'amendement n'a pas
encore été lu n'en reçoit pas, plutôt qu'une notice approximative.

**Mise à jour quotidienne.** Chaque jour à 06:50 (Europe/Paris),
`scripts/veille_votes_quotidien.sh` enchaîne : moisson des amendements nouveaux — 400 scrutins au plus
par passage, les plus récents d'abord —, rédaction des notices manquantes — 400 au plus par passage,
écrites au fur et à mesure pour qu'une interruption ne perde rien —, rendu, publication vers le VPS B,
puis contrôle HTTP de la page publiée. Sortie vide = succès ; un contrôle impossible est traité
comme un incident, jamais comme un silence. Le cron hebdomadaire du lundi appelle le même générateur,
pour que les deux chemins ne puissent pas diverger.

**Fichiers.** `veille_votes.py` (rendu), `moisson_amendements.py` (dispositifs des amendements),
`notices_scrutins.py` (notices), `grille.py` (13 thèmes, 62 sujets, vocabulaire de titre),
`data/lois_votes/` (dispositifs lus, notices ; l'instantané `.gz` est versionné, le fichier de travail
ne l'est pas).

**Limites assumées.** Les 41 textes « Autres textes » n'ont ni commission saisie ni vocabulaire de
politique publique identifiable : ils sont réunis sur une page dédiée plutôt que rangés au hasard. Le
stock ancien de scrutins non lus se résorbe de 400 par jour ; seuls les scrutins récents sont garantis
lus le jour même.

**Mesure d'audience.** Les 334 pages de la veille législative portent le même dictionnaire Matomo que
les autres pages de l'observatoire, injecté par `G.matomo()` depuis l'en-tête commun de
`veille_votes.py` (correctif du 7 décembre 2026 : l'appel vivait dans `veille_lois.py`, l'ancien
générateur, et l'arbre entier échappait donc à la mesure). Le contrôle se fait en comptant les
occurrences de `_paq` dans le HTML **servi**, page par page, jamais en supposant qu'un gabarit suffit :
un générateur qui contient l'appel ne dit rien de la page que la production sert.

## Vérifications faites (14/09/2026)

- Routes : `/observatoire/`, `/observatoire/sondages/`, `/observatoire/candidats/`,
  `/observatoire/backtest/` → 200 ; `/observatoire/inexistant` → 404 ; l'ancien chemin `/simulation`
  → 301 permanent vers `/observatoire`.
- Pages publiques : `robots: index, follow`, aucun `X-Robots-Tag` en production, les quatre URL
  déclarées dans le sitemap du site.
- Thème clair et sombre : contrastes mesurés dans les deux thèmes, **aucun texte sous le seuil AA**
  sur les quatre pages.
- Lisibilité multi-format : débordement horizontal nul à 390, 768 et 1180 px.
- Texte : aucun chiffre saisi à la main, aucun jeton non remplacé dans le HTML servi.
- Copie de relecture : 401 (mot de passe) et `noindex, nofollow` — elle ne peut pas être indexée.

## Suite envisagée

- **étendre le rétro-test à la dernière ligne droite** (J−30, J−10) : nécessite une compilation 2022
  plus complète qu'une source sous licence ne fournit pas aujourd'hui ;
- correction des effets de maison (ce que fait la prévision bayésienne) ;
- moyenne glissante publiée jour par jour ; export CSV/JSON publics ;
- **Cadre légal** (traité le 14/09/2026, à relire avant chaque mise en ligne) :
  - **art. 2 de la loi n° 77-808 du 19 juillet 1977** : la première publication d'un sondage est
    accompagnée du nom de l'organisme, du commanditaire et de l'acheteur, du nombre de personnes
    interrogées, des dates d'interrogation et de la mention des marges d'erreur. Satisfait par le
    tableau « Sources, traçabilité et mentions légales » de la page Agrégation.
  - **art. 3** : les instituts déposent une notice auprès de la Commission des sondages (questions
    posées, méthode d'échantillonnage, taux de non-réponse), publiée sur son site. Nous ne la
    reproduisons pas et le disons explicitement.
  - **loi organique n° 2021-335 du 29 mars 2021** : pour la prochaine présidentielle, toute
    publication de sondage doit être accompagnée des marges d'erreur des résultats publiés.
  - **art. 11** : interdiction de publier, diffuser ou commenter un sondage électoral la veille et le
    jour du scrutin ; pour la présidentielle, à compter du samedi précédant le scrutin à 0 h jusqu'à la
    fermeture du dernier bureau de vote. **Mécanisme en place** : `SCRUTINS` (dates des tours, à
    renseigner dès leur fixation par décret) — `main()` remplace alors les pages par un avis de
    suspension et n'écrit aucun chiffre (testé).
  - **art. 12** : amende de 75 000 €, notamment pour usage impropre du mot « sondage » — d'où la
    règle de rédaction : la page parle de « moyenne de sondages », jamais de « notre sondage », et ne
    se présente jamais comme une simulation de vote.
  - **communiqué de la Commission des sondages du 14 septembre 2026** : à compter du 15/09/2026, les
    enquêtes d'opinion liées au débat présidentiel 2027 — hors intentions de vote — entrent dans le
    champ de la loi, les médias qui les publient devant en respecter les articles 2 et 3.

## Sources et licences

- **Sondages** : compilation [MieuxVoter/presidentielle2027](https://github.com/MieuxVoter/presidentielle2027),
  licence MIT. Les enquêtes appartiennent à leurs instituts et commanditaires ; ce dépôt ne les
  redistribue pas, il en recalcule des agrégats à partir de la compilation publique.
- **Résultats officiels de 2022** : ministère de l'Intérieur (données publiques), recoupés avec
  Wikipédia (CC BY-SA) pour contrôle — seuls les résultats officiels sont publiés.
- **Candidatures** : recensement de La Chaîne parlementaire, complété ligne par ligne par la source de
  première main citée dans `data/candidats2027.json`.
- **Liste officielle des candidats** : Conseil constitutionnel, publiée au *Journal officiel* — seul
  document qui fait foi.
- **Prévision bayésienne citée pour comparaison** : [whyalwaysrose/presidentielle-2027](https://github.com/whyalwaysrose/presidentielle-2027),
  licence MIT.

Le code de ce dépôt est sous licence MIT (`LICENSE`).
