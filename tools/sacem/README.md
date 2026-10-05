# Maps du campus (`campus.tmj`, `test.tmj`, `campus-archive.tmj`)

Depuis le 05/10/2026, la map en ligne (`https://map.umani.town/@/campus`) est le campus étendu
de 60 à 108 tuiles de large, avec le bâtiment SACEM. Trois maps vivent dans le repo, chacune
avec ses propres peintures et son propre script ; le workflow GitHub les construit toutes :

| Map | Rôle | Room | Peintures | Script |
|---|---|---|---|---|
| `campus.tmj` | **production**, tout le monde | `/@/campus` (`campus.wam`) | `tilesets/campus/` | `campus.js` |
| `test.tmj` | essais, copie de la prod au 05/10 | `/@/test` (`test.wam`) | `tilesets/test/` | `test.js` |
| `campus-archive.tmj` | ancien campus 60×93 (ex `map.tmj`), figé (sources jamais modifiées) | `/@/campus-archive` | `tilesets/Coolio/` | `campus-archive.js` (ex `script.js`) |

Une room ne change pas de lien quand sa map change : seul `mapUrl` dans son `.wam` (map-storage)
est modifié par PATCH. Les objets, aires, bibliothèque de cours et tag d'accès vivent dans le `.wam`,
pas dans le repo.

## Fichiers

| Fichier | Rôle |
|---|---|
| `campus.tmj` / `test.tmj` | les maps (générées, ne pas éditer à la main sauf collisions dans Tiled) |
| `campus.js` / `test.js` | `campus-archive.js` + gestion du toit SACEM : l'intérieur est couvert par plusieurs aires rectangulaires `roof_sacem`, `roof_sacem_2`… (calculées par `build_map.py` : tuiles atteignables seulement par la porte, murs compris), un compteur masque `roofs/sacem` tant qu'on est dans l'une d'elles. Si le nombre d'aires change à la régénération (ligne « aires intérieures » du build), mettre à jour la liste `sacemAreas` du script. |
| `tilesets/campus/*.png`, `tilesets/test/*.png` | les 7 peintures étendues (108×93 tuiles) + godray étendu, une copie par map |
| `paint-sacem/` | entrées du builder : `water.json` (eau animée), `collisions.png` (zone d'extension), `clears.json` (tuiles vidées dans le campus : arbre, foyers), `areas.json` (aire `roof_sacem` avec sa description « interior » : graine, point extérieur, couloir de la porte), `ring.json` / `props.json` (rochers et décor clonés, positions en tuiles) |
| `tools/build_map.py` | génère un .tmj à partir de `campus-archive.tmj` (campus d'origine) + peintures étendues (gère l'extension en largeur) |
| `tools/refresh-coverage.mjs` | `prebuild` : remet les calques de tuiles en phase avec les peintures (même règle que `--paint-coverage`) |
| `tools/sacem/build_ext.py` | construit les peintures étendues (herbe/sable/mer/rochers/décor clonés du campus, chemin, bâtiment) |
| `tools/sacem/assets/ps_base.png`, `ps_toit.png` | calques Photoshop de David (hall vide = base, toit avec l'auvent de l'entrée) à l'échelle map (0,72, décalage 21 px pour caler la porte sur une tuile) |
| `public/entities/sacem/` | collection d'entités SACEM pour l'éditeur de map (mobilier détouré par David, réduit à 0,72, canevas multiples de 32) : `sacem.json` + un PNG par objet/orientation. Servie par GitHub Pages : `https://goldeymusic.github.io/Umani.town/entities/sacem/sacem.json` ; à déclarer dans le `.wam` de la room (`entityCollections`) |

## Régénérer

```
python3 tools/sacem/build_ext.py
python3 tools/build_map.py --src campus-archive.tmj --paintings tilesets/campus --paint paint-sacem --out campus.tmj --script campus.js --name "UMANI Town" --keep-collisions campus.tmj --paint-coverage
```

## Peintures retouchées dans Photoshop (depuis le 28/09)

Les 7 peintures de `tilesets/campus/` (et leur copie `tilesets/test/` pour la map d'essais) (`coolio_floor`, `general shadow`, `coolio_walls`, `coolio_furniture`, `coolio_outer plant`, `coolio_above`, `coolio_roof`, empilées dans cet ordre, le woka entre `outer plant` et `above`) sont la source de la map : David les retouche dans Photoshop, `build_ext.py` ne les réécrit plus (liste `KEEP.txt` dans chaque dossier). Règles : même taille de document (3456 × 2976), même position, PNG 8 bits avec transparence, même nom, un fichier par calque ; chaque pixel est affiché 1:1 (sous l'eau animée, les tuiles d'eau passent par-dessus le sol). Le god ray (3520 × 4000, fenêtre décalée de 32 px, opacité 43 %) et l'eau (tuiles animées) ne sont pas des peintures retouchables.

La peinture fait foi (`--paint-coverage`) : une tuile de calque existe là où sa peinture a des pixels, et seulement là (donc pas de tuiles vides en plus pour l'optimiseur : 144 chunks). Le script `tools/refresh-coverage.mjs`, lancé automatiquement avant chaque build (`prebuild`, y compris dans l'action GitHub), applique la même règle à `campus.tmj` et `test.tmj` : un élément ajouté dans une zone vide apparaît au push suivant, sans régénération. Toits de l'extension : pixels dans le rectangle `paint-sacem/roof-rect.json` (tuiles x 68–102, y 31–65, le canevas du bâtiment) → `roofs/sacem` (effacé par la porte), ailleurs → `roofs/ext` (jamais effacé) ; le campus garde ses 4 calques de toits d'origine. Cas particuliers conservés tels quels : la statue animée dans `above` (4 tuiles) et les 20 tuiles de `furniture/above`.

`--keep-collisions campus.tmj` reprend le calque `collisions` du fichier existant (retouches faites dans Tiled par David le 10/09) au lieu de le recalculer ; l'omettre pour revenir aux collisions calculées. Dans les deux cas, les tuiles de `paint-sacem/walls-side.json` (murs latéraux et pied des murs du fond / bibliothèques, calculées par `build_ext.py` : toute tuile contenant ≥ 25 % de ces pixels) sont toujours bloquées : on ne peut pas être derrière un mur qui est à côté de soi, donc on ne le traverse pas ; le couloir de la porte (3 tuiles) est exempté. Restent franchissables et masquants : la bande du mur avant et la face intérieure du mur du fond (accès par l'extérieur).

Dépendances Python : Pillow, numpy, scipy.

## Essayer sans toucher à la prod

1. Retoucher les peintures de `tilesets/test/` (ou les collisions de `test.tmj`), commit + push : le workflow
   reconstruit `dist/test.tmj`, visible sur `https://map.umani.town/@/test` (cache GitHub Pages : ~10 min).
2. `campus.tmj` et `tilesets/campus/` ne bougent pas : la prod n'est pas affectée.

## Passer un essai en production

Copier les peintures validées de `tilesets/test/` vers `tilesets/campus/` (même nom), reporter les
éventuelles collisions de `test.tmj` dans `campus.tmj`, commit + push. Si un essai a besoin d'entités
ou d'aires nouvelles, les ajouter dans `campus.wam` (éditeur de map en ligne ou PATCH).

## Ajuster

- Collisions du bâtiment : ouvrir `campus.tmj` (ou `test.tmj`) dans Tiled, calque `collisions` (tuile BLOCK de WA_Special_Zones), Cmd+S, push. Ne pas laisser d'autres calques masqués ou à opacité réduite : ces réglages sont enregistrés et appliqués en jeu (l'opacité du calque `collisions` seule est sans effet, le build efface ces tuiles).
- Profondeur : `build_ext.py` classe chaque pixel de mur d'après la direction du sol du hall le plus proche : sol au-dessus → mur avant → peinture `above` (le woka passe derrière) ; sol à côté → mur latéral → `walls` (le woka qui le longe reste devant, pas de demi-masquage) ; sol au-dessous → mur du fond : `walls` à moins de 40 px du sol (pied du mur, bibliothèques), `above` au-delà (face intérieure vue depuis l'extérieur, le woka y est caché). La décision est prise par tuile (classe majoritaire) pour éviter les demi-masquages dans une même case. Limite inhérente aux calques : dans une case mêlant sol et mur avant, le woka est coupé par l'arête du mur (effet « derrière le parapet »).
  Le bâtiment a 347 tuiles bloquées : tout ce qui n'est pas le sol du hall (murs et leurs faces intérieures, bibliothèques, plantes de l'entrée ; le présentoir est franchissable) ; l'open space, l'entrée et le parvis sont libres ; seule l'emprise de la base bloque derrière, on passe juste derrière le mur (caché par le toit).
- Décor : `paint-sacem/props.json` = liste `[objet, colonne, ligne]` (objets : `arbre`, `arbre2`, `palmA`,
  `palmC`, `palmD`, `palmE`, `buisson`, `fleur`, `palmbush`, `rocher`), puis régénérer.
- Position du bâtiment : `PX, PY` dans `build_ext.py` (actuellement colonne 68, ligne 31 ; porte colonne 84, bas du parvis ligne 62,8). Échelle `S_`/`OFF` (0,72 / 21 px) : à changer avec les calques `assets/`.

## Mobilier (collection d'entités)

Générée par `tools/sacem/build_entities.py` à partir des détourages de David (`~/Downloads/Objets séparés`, échelle master 1500 px) :
`python3 tools/sacem/build_entities.py` (options : dossier des exports, dossier de sortie, planche de contrôle).
Règles : chaque objet est rééchantillonné depuis l'export master (LANCZOS) à 0,72 × 0,65 = 0,47 (le mobilier du PSD est à l'échelle de l'architecture, 65 % validé par David face aux wokas), sauf échelles propres `SCALE` (Point info 0,75 ; « Tapis rond (grand) » 0,85, doublon du tapis) ; objet calé en bas de son canevas, position horizontale choisie pour bloquer le moins de tuiles ;
collision = bande de base (20 px au-dessus des pieds : accueil, bureau), socle (plantes, machine à café, table basse) ou polyligne `LINE` mesurée sur l'export (cloison vitrée : chevron, la base du panneau haut est cachée par le panneau bas) ; les grilles sont rendues 4-connexes (pas de passage en diagonale) ;
canapé, fauteuils et tapis sont franchissables ; le tapis est sous les wokas, les sièges sous le woka qui s'y tient, la cloison est toujours dessinée devant (`depthOffset`).
Déclaration dans la room (token map-storage) :
`curl -X PATCH "https://coolio-town-14561.map-storage.workadventu.re/test.wam" -H "Authorization: Bearer TOKEN" -H "Content-Type: application/json-patch+json" -d '[{"op":"add","path":"/entityCollections/-","value":{"url":"https://goldeymusic.github.io/Umani.town/entities/sacem/sacem.json","type":"file"}}]'`
