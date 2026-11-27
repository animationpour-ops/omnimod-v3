# Omnimine — « Minecraft mais tout se mine » (v4)

Mod **Forge 1.20.1** (47.x). Avec une **pioche en bedrock** (Omniminage déjà dessus), tu peux miner **n'importe quoi** :
des mobs, le **Soleil**, la **Lune**, des **éclairs** (les vrais, ceux de l'orage) et même des **structures entières**.
Tout atterrit dans ton inventaire et se transforme en objets à pouvoirs, avec plein d'effets visuels et de sons.
Pour finir la vidéo : tu mines **l'œuf du dragon**, il éclot en une **pioche en bois**, et avec elle tu **mines ton propre
inventaire**… ce qui te tue.

> ⚠️ Ce mod a été écrit sans pouvoir le compiler ni le lancer (pas de Minecraft dans mon environnement).
> Si GitHub affiche des erreurs, envoie-moi le log rouge et je corrige (comme pour Néant).

## Nouveautés de la v4 (la fin de la vidéo + tes retours)

- **L'œuf du dragon se mine** avec la pioche en bedrock (clic gauche maintenu, ~3 s) et **ne se téléporte pas**. Tu
  obtiens un **Œuf spécial**.
- **L'œuf spécial éclot** : pose-le, il se fissure (fissures vanilla) pendant ~5 s, puis une **pioche en bois** avec
  l'enchantement **Inventory Breaker** jaillit de l'œuf.
- **Inventory Breaker** : avec cette pioche en main, ouvre l'inventaire (**E**) et **maintiens le clic gauche** sur le
  panneau : les fissures de minage vanilla se posent sur tout l'inventaire, des failles partent du point de frappe,
  l'écran tremble, des éclats volent. À 100 % l'inventaire **éclate** et **tu meurs** (« … a brisé son propre
  inventaire ») : c'est la **fin de la vidéo**. Rien n'est vraiment détruit, c'est un décor d'écran.
- **Retour à un craft basique pour la pioche en bedrock** : **3 blocs de bedrock en haut + 2 bâtons** (la forme d'une
  pioche vanilla). Plus de table de forge.
- **Texture de la pioche en bedrock** : la même pioche noire / grise, mais avec un **manche en bois** comme les pioches
  de base.
- **Bedrock Breaker à tous les coups** : le livre est **dans le coffre de chaque forge de village** (forgeron d'armes,
  forgeron d'outils, armurier). Le libraire le vend toujours aussi.
- **Fissures visibles pour toi** : les fissures de minage vanilla sur un bloc miné (œuf, bedrock, structure) n'étaient
  envoyées qu'aux **autres** joueurs, pas à celui qui mine. Corrigé : tu les vois aussi (fichier `MiningManager`).
- Deux commandes de test en plus : `/omnimine oeuf` et `/omnimine inventaire`.

Si tu avais la v3 : le `.jar` garde le même nom (`omnimine-1.0.0.jar`), remplace-le dans `mods` (ne garde pas les deux).

## Rappel des nouveautés de la v3

- **Pioche en bedrock avec l'enchantement Omniminage d'office**, texture noire / gris foncé. Nouvel enchantement
  **Bedrock Breaker** (pioche en **diamant ou netherite**) : il permet de **miner le bedrock**. (La recette de la v3 à la
  table de forge est remplacée par le craft basique de la v4.)
- **Structures minées en 3D** : « Structure : X » est une **miniature 3D** de la structure (vraies textures vanilla),
  comme les essences de mobs.
- **Structures évoluées = la structure cheat posée dans le monde** : un clic droit et la structure **se construit
  devant toi** (couche par couche, avec lumière et sons). Les items cheat sont dans le **coffre** de la structure.
- **Fissures bien posées** : sur un mob, les fissures vanilla épousent **son modèle** (tête, corps, bras, jambes) au lieu
  d'un cube ; sur un éclair, elles forment un manchon **le long de l'éclair** en zigzag.
- L'infobulle de la pioche ne parle plus du paratonnerre.
- **Correctif (24/11)** : les fissures n'apparaissaient pas sur l'éclair (cachées derrière le dessin de la foudre, qui
  écrit la profondeur). Le manchon de fissures est maintenant un peu plus large que l'éclair et l'enveloppe, avec de
  grandes images de fissures pour qu'elles se voient de loin. Seuls `client/VfxDraw.java` et `client/FxMining.java` changent.

---

## 1. Compiler avec GitHub

1. Sur github.com → **New repository** (privé, c'est très bien).
2. Dézippe `omnimine_mod.zip`. Dans le dépôt : **Add file → Upload files**, puis glisse **tout le contenu** du dossier
   (pas le dossier lui-même) : `.github`, `gradle`, `src`, `build.gradle`, `gradle.properties`, `settings.gradle`,
   `gradlew`, `gradlew.bat`, `.gitignore`, `README.md`.
   - Les dossiers qui commencent par un point (`.github`) sont cachés sous Windows/Mac. Si l'onglet **Actions** reste
     vide, crée le fichier à la main : **Add file → Create new file**, nom `.github/workflows/build.yml`, et colle le
     contenu du fichier `build.yml` du zip.
   - Si tu mets à jour un dépôt de la v3 : envoie tout par-dessus (surtout `src`, en gardant l'arborescence des
     dossiers). 12 fichiers Java sont nouveaux (`SpecialEggBlock`, `SpecialEggItem`, `InventoryBreakerEnchantment`,
     `AddBreakerBookModifier`, `ModBlocks`, `ModLoot`, `EggGuard`, `InventoryBreak`, `InventoryBrokenPacket`, `GuiFx`,
     `InventoryMining`, `InventoryShatterScreen`), plusieurs autres ont changé, et il y a de nouveaux fichiers de
     données dans `src/main/resources/data` (butin des coffres, type de dégâts, tags). La recette de la pioche
     (`recipes/bedrock_pickaxe.json`) garde le même nom de fichier : elle est simplement remplacée.
3. **Commit changes**. L'onglet **Actions** lance « Build mod » tout seul (3 à 6 minutes la première fois).
4. Quand c'est vert ✔ : ouvre l'exécution, tout en bas **Artifacts → `omnimine-jar`**, télécharge, dézippe :
   tu obtiens `omnimine-1.0.0.jar`.
5. Mets le `.jar` dans le dossier `mods` de Minecraft **1.20.1 avec Forge 47.3.0 ou plus récent**.
   Pour un serveur, le mod doit être installé côté serveur **et** côté client.
6. Si c'est rouge ✖ : clique sur le job **build** → étape **Compiler**, copie les lignes contenant `error:` et envoie-les.

## 2. Démarrage rapide (tournage)

Commandes (opérateur / triche activée) :

| Commande | Effet |
|---|---|
| `/omnimine kit` | pioche en bedrock (Omniminage dessus) + livre Bedrock Breaker |
| `/omnimine tout` | le kit + épée, bottes, armure d'éclair, 8 essences de mobs, 11 structures minées **et** 11 structures évoluées, **l'œuf spécial et la pioche Inventory Breaker** |
| `/omnimine oeuf` | l'**œuf spécial** (celui qu'on obtient en minant l'œuf du dragon) : pose-le et il éclot |
| `/omnimine inventaire` | directement la **pioche en bois Inventory Breaker** (pour tester la fin de la vidéo) |
| `/omnimine construire <structure>` | pose tout de suite la structure cheat devant toi (ex. `desert_pyramid`), sans l'objet : pratique pour tester |
| `/omnimine breaker` | une pioche en diamant avec Bedrock Breaker (pour récupérer du bedrock) |
| `/omnimine livre` | le livre Bedrock Breaker |
| `/omnimine orage` | lance simplement un **orage** (comme `/weather thunder`). Le mod ne crée **aucun** éclair : il te faut un paratonnerre en cuivre (voir §4) |
| `/omnimine ciel` | ramène tout de suite le Soleil et la Lune s'ils ont été minés |
| `/omnimine soleil` · `lune` | donne l'épée du Soleil · les bottes lunaires |

## 3. Obtenir la pioche en bedrock (un craft tout simple)

1. **Bedrock Breaker** : il y a un livre **dans le coffre de chaque forge de village** (forgeron d'armes, forgeron
   d'outils et armurier), **à tous les coups**, un par coffre. Le **libraire** (villageois bibliothécaire) le vend aussi
   contre **1 bloc d'émeraude**, dès le niveau novice (échange garanti : le mod remplace ses échanges de niveau 1 par
   celui-là et « 24 papiers → 1 émeraude »). À l'enclume, applique-le sur une **pioche en diamant ou en netherite**.
   Le livre est ajouté **quand le coffre se remplit, c'est-à-dire à sa première ouverture** : un village déjà généré dont
   tu n'as jamais ouvert les coffres l'aura aussi, mais pas un coffre déjà vidé avant l'installation du mod.
2. **Mine 3 blocs de bedrock** avec cette pioche : maintiens le clic gauche dessus (environ 3,5 s chacun, à moins de
   5 blocs). Chaque bloc de bedrock va directement dans ton inventaire (le bedrock est tout en bas du monde, vers Y = −64).
3. **Table de craft**, comme une pioche vanilla : **3 blocs de bedrock en haut** et **2 bâtons** au milieu.

   ```
   [bedrock] [bedrock] [bedrock]
   [       ] [ bâton ] [       ]
   [       ] [ bâton ] [       ]
   ```

   Tu obtiens la **Pioche en Bedrock**, incassable, très rapide sur les blocs, avec **Omniminage** déjà dessus. Elle
   mine aussi le bedrock et l'œuf du dragon.

La pioche en bedrock est noire / gris foncé (silhouette de la pioche vanilla, reflets gris clair) avec un **manche en
bois** comme les pioches de base. Si tu veux exactement ton image, remplace simplement
`src/main/resources/assets/omnimine/textures/item/bedrock_pickaxe.png` (16×16).

## 4. Miner (« tout se mine »)

**Maintiens le clic gauche** : le minage est progressif comme dans Minecraft (barre de progression dans la barre d'action,
**fissures vanilla** qui se creusent sur la cible, bruits de pierre, particules). Si tu relâches, la progression retombe.
La cible se fige pendant le minage (un mob ne bouge plus).

| Cible | Comment | Tu obtiens |
|---|---|---|
| **Mob** (squelette, creeper, zombie, araignée, gardien, villageois, golem de fer, enderman) | viser à moins de 5 blocs | une **essence** du mob (mini-modèle 3D) |
| **Soleil** | viser le Soleil dans le ciel (de jour) | **Épée du Soleil** — le Soleil disparaît, la nuit tombe, il revient après ~90 s |
| **Lune** | viser la Lune (de nuit) | **Bottes Lunaires** |
| **Éclair** | viser l'éclair figé (jusqu'à 72 blocs), voir ci-dessous | une pièce de l'**armure d'éclair** (d'abord une pièce que tu n'as pas encore) |
| **Structure** | **accroupi (Shift)** + clic gauche maintenu sur un bloc de la structure | **Structure : X** (miniature 3D ; la structure se dissout du paysage) |
| **Bedrock** | viser un bloc de bedrock (pioche en bedrock, ou diamant/netherite avec Bedrock Breaker) | un **bloc de bedrock** |
| **Œuf du dragon** | viser l'œuf (pioche en bedrock) : il ne se téléporte pas, voir §6 | l'**Œuf spécial** |

Temps de minage de base (réglable) : mobs 2 à 5,5 s (villageois 2 s, golem de fer 5,5 s) · éclair ~1,2 s · Lune 6 s ·
Soleil 7 s · structures 6 à 10 s · bedrock 3,5 s · œuf du dragon 3 s.

### Récolter un éclair (récolte naturelle, comme dans le jeu)

1. Fabrique un **paratonnerre en cuivre** (3 lingots de cuivre en colonne) et pose-le **tout en haut** d'une tour ou
   d'une colline : il doit être le point le plus haut de sa colonne, sinon la foudre l'ignore. Il faut un biome où il
   pleut (pas de désert, pas de biome neigeux).
2. Garde la **pioche en bedrock dans ton inventaire** et reste à moins de **64 blocs** du paratonnerre (`boltCaptureRadius`).
3. Il faut un **orage** : attends-le, ou tape `/omnimine orage` (ou `/weather thunder`).
4. Quand la **vraie foudre** de l'orage tombe sur ton paratonnerre, elle est **figée dans le ciel** pendant 14 s
   (`boltFreezeSeconds`), avec tonnerre et message dans la barre d'action. Vise-la et maintiens le clic gauche
   environ 1 seconde : les fissures s'enroulent le long de l'éclair, il se brise et tu obtiens une pièce de l'armure d'éclair.
5. Si tu ne la mines pas à temps, elle retombe pour de vrai, comme une foudre normale (feu, dégâts, creepers chargés…).

La foudre d'orage tombe au hasard autour des joueurs, pas sur commande : en orage, compte en moyenne une foudre toutes
les quelques dizaines de secondes, et le paratonnerre attire celles qui tombent à moins de 128 blocs. Pour accélérer,
monte la **distance de simulation** (Options → Vidéo) et laisse tourner l'orage. Pour que **n'importe quel éclair** proche
soit capturé même sans paratonnerre, mets `boltNeedsRod = false` dans la config.

## 5. Les pouvoirs

Les pouvoirs sont conçus pour être **très destructeurs** : explosions sans objets au sol (donc pas de lag), cratères
irréguliers, tunnels, failles, gros dégâts. Les gros pouvoirs te donnent une résistance temporaire au moment de
l'impact pour que tu ne t'auto-détruises pas. Tout ce qui détruit le décor se coupe d'un coup avec `terrainDestruction = false` (les dégâts aux mobs
restent).

**Essences de mobs** (clic droit, 1 pouvoir chacune, avec recharge) :

| Essence | Pouvoir | Recharge |
|---|---|---|
| Squelette | **Tempête d'os** : 3 s de pluie d'os sur 11 blocs de rayon, chaque os creuse un petit cratère et inflige des dégâts, grosse explosion finale | 6 s |
| Creeper | **Explosion verte** : la zone se charge, puis explosion de puissance 14 (plus de 3 fois la TNT), énorme cratère, 8 explosions supplémentaires autour, tout est projeté sur 24 blocs | 9 s |
| Zombie | **Souffle de peste** : cône de 22 blocs, Wither III, Faiblesse III et Lenteur, toute la végétation du cône fane, tu te soignes | 7 s |
| Araignée | **Toile géante** : 260 fils sur 10 blocs de rayon, les ennemis sont attirés, Lenteur V et mordus (24 dégâts au total) | 8 s |
| Gardien | **Rayon** : charge de 1,5 s, puis perce tout sur 60 blocs (tunnel de 6 blocs de large, 40 dégâts) et explose au bout | 10 s |
| Villageois | **Cri du village** : 3 ondes sonores jusqu'à 20 blocs, 14 dégâts, nausée, verre / feuilles / plantes brisés, émeraudes qui jaillissent | 7 s |
| Golem de fer | **Frappe** : le sol se fend en 12 failles profondes sur 16 blocs, des dizaines de blocs sont arrachés, tout est catapulté (40 dégâts) | 9 s |
| Enderman | **Passage de l'ombre** : téléportation à 50 blocs vers ta visée **en creusant un tunnel dans tout le décor**, 30 dégâts aux ennemis traversés, onde de choc à l'arrivée | 6 s |

**Épée du Soleil** :
1. Chaque coup embrase la cible (15 s) et déclenche une éruption solaire de 7 blocs : dégâts, projection, feux qui se
   propagent au décor. Tu es insensible au feu.
2. Clic droit (recharge 12 s) : un rayon du Soleil s'abat jusqu'à 96 blocs. Après 1,5 s de charge : explosion, cratère
   de 15 blocs (le centre est vaporisé, le pourtour devient magma et braises), 90 dégâts et incendie sur 18 blocs.

**Bottes Lunaires** :
1. Gravité lunaire : super saut (Saut amélioré IV), **deux sauts de plus en l'air** (appuie sur saut ; chacun projette
   les ennemis proches), aucun dégât de chute.
2. Accroupi en l'air : plongeon, puis **impact lunaire** de 16 blocs : cratère, explosion, 60 dégâts, Lenteur IV, petites
   explosions en couronne.

**Armure d'éclair** (1 pouvoir par pièce, modèle Netherite repeint) :
- **Casque** : foudre en chaîne. Chaque coup au corps à corps frappe ta cible (+12 dégâts) puis la foudre saute d'ennemi
  en ennemi (jusqu'à 10, à 13 blocs maximum entre chaque), 16 dégâts et une explosion à chaque saut.
- **Plastron** : décharge statique. Quand on te frappe, une onde de 14 blocs foudroie et projette tout le monde
  (30 dégâts, Lenteur IV), puis 8 foudres explosives tombent autour de toi (recharge 2 s). Immunité à la foudre.
- **Jambières** : course foudroyante. **+60 % de vitesse en permanence** (attribut de l'armure) et **Rapidité IV** dès que
  tu cours : vitesse folle. Tu défonces les murs devant toi, la traînée électrique foudroie et ralentit les ennemis,
  et la foudre frappe l'ennemi le plus proche (22 dégâts) toutes les 0,75 s.

### Structures évoluées : la structure cheat se pose dans le monde

Une structure minée est inutile seule. **Table de craft** : la **structure au centre** entourée de **8 blocs**
correspondants (l'infobulle le rappelle) = la **structure évoluée**.

**Clic droit avec la structure évoluée** : une colonne de lumière marque l'emplacement, puis la **structure cheat se
construit devant toi** en 2 à 4 secondes (de bas en haut, étincelles et bruit de pierre), **façade tournée vers toi**.
L'emplacement est dégagé automatiquement (arbres, relief, plantes) et des fondations comblent le vide sous la structure.
Les **items cheat** sont dans le **coffre** de la structure (indiqué dans le tableau). L'objet est consommé (pas en
créatif). La structure est toujours posée à 3 blocs devant toi : dégage un peu de place si possible.

| Structure | 8 blocs autour | La structure cheat | Dans son coffre |
|---|---|---|---|
| Village | blocs de foin | place pavée, 4 maisons (pointe de toit en or), clocher à sommet en or avec cloche | 2 totems, 16 pommes dorées, 8 blocs d'émeraude |
| Avant-poste de pillards | bûches de chêne noir | haute tour en chêne noir sur socle de pierre noire polie, créneaux et toit en or, échelle intérieure | arbalète (Charge rapide III, Perforation IV), 64 fusées, 1 totem |
| Manoir | planches de chêne noir | grand manoir à deux étages, colonnes en or, grand toit | 4 totems, 2 pommes dorées enchantées |
| Monument océanique | seaux d'eau | monument en prismarine à tours, salle du trésor en or, lanternes marines | trident (Empalement V, Loyauté III, Canalisation), 2 conduits, cœur de la mer |
| Pyramide du désert | grès | pyramide à gradins aux bandes d'or, sommet en diamant, salle intérieure | 6 pommes dorées enchantées, 32 TNT |
| Temple de la jungle | pierre moussue | temple à trois étages, anneaux d'or, sommet en émeraude | 32 pommes dorées, livre Réparation |
| Forteresse du Nether | briques du Nether | tour en briques rouges, pont, créneaux, bandes d'or | 4 lingots de netherite, 3 crânes de wither squelette |
| Bastion | pierre noire | donjon en pierre noire à 4 tours, or, dalle centrale | 6 lingots de netherite, 16 blocs d'or, 1 pomme dorée enchantée |
| Cité de l'End | blocs de purpur | tour de purpur à 3 niveaux, bandes d'or, tige d'End | élytres, 64 fusées, 2 shulker boxes, tête de dragon |
| Forteresse (Stronghold) | pierre taillée | salle du portail (cadre décoratif, sans portail actif), bibliothèque, 4 tours | 12 yeux d'ender, 16 perles, 1 totem |
| Cité antique | deepslate taillée | grande salle en deepslate, sculk, lanternes d'âme, 4 tours | livre Réparation, 8 éclats d'écho, 2 totems, 2 pommes dorées enchantées |

Tu peux tester une structure sans la craft : `/omnimine construire desert_pyramid` (les noms : `village`,
`pillager_outpost`, `woodland_mansion`, `ocean_monument`, `desert_pyramid`, `jungle_temple`, `nether_fortress`,
`bastion`, `end_city`, `stronghold`, `ancient_city`).

## 6. La fin de la vidéo : l'œuf, la pioche en bois, l'inventaire

1. **Mine l'œuf du dragon** avec la **pioche en bedrock** : maintiens le clic gauche dessus (~3 s, à moins de 5 blocs).
   Tant que tu tiens cette pioche, un clic sur l'œuf **ne le téléporte pas** (le mod annule le clic) ; l'œuf se
   fissure comme un bloc qu'on mine, puis disparaît et tu reçois l'**Œuf spécial** (objet brillant). Sans la pioche en
   bedrock, l'œuf du dragon se téléporte comme d'habitude.
2. **Pose l'œuf spécial** (clic droit sur un bloc). Il a la forme de l'œuf du dragon et **éclot** : pendant ~5 s
   (`eggHatchSeconds`) des fissures vanilla se creusent sur l'œuf en 9 étapes, avec des craquements de plus en plus aigus
   et des particules de portail. À la fin : flash, grondement du dragon, et une **pioche en bois** jaillit de l'œuf (elle
   brille et ne disparaît jamais). Elle porte l'enchantement **Inventory Breaker**. Si tu casses l'œuf avant la fin, il
   retombe en objet et tu peux le reposer.
3. **Prends cette pioche en main** (case sélectionnée de la barre), appuie sur **E** pour ouvrir l'inventaire, puis
   **maintiens le clic gauche sur le panneau** de l'inventaire :
   - la pioche frappe l'écran (bruits de pierre et de verre), le panneau **tremble** de plus en plus, des éclats volent ;
   - les **fissures de minage vanilla** (stades 0 à 9) se posent sur tout l'inventaire, et de grandes **failles noires**
     partent du point de frappe en se ramifiant ;
   - à 25 %, 50 % et 75 % : un gros craquement ;
   - si tu **relâches**, tout repart de zéro (comme le minage normal). Durée : ~6 s (`inventoryMineSeconds`).
4. À 100 %, l'inventaire **éclate** : le panneau se casse en morceaux (le vrai dessin de l'inventaire, découpé), tes
   objets sont projetés, flash blanc, l'écran s'assombrit et « L'INVENTAIRE S'EST BRISÉ » s'affiche. Puis **tu meurs** :
   message de mort « *<joueur> a brisé son propre inventaire* », puis l'écran de mort. Cette mort passe l'armure, les
   effets, le totem d'immortalité et même le mode créatif. C'est la **fin de la vidéo**.

À savoir :
- **Rien n'est vraiment cassé** : tout se passe à l'écran. Après la mort, l'inventaire est normal. Tes objets tombent
  comme pour n'importe quelle mort (fais `/gamerule keepInventory true` si tu veux les garder pour tourner).
- Tant que tu tiens la pioche Inventory Breaker en **main principale**, le clic gauche sur un inventaire sert à miner : tu
  ne peux plus déplacer d'objets au clic gauche. Change de case de la barre avant d'ouvrir l'inventaire pour jouer
  normalement.
- Cet enchantement ne s'obtient **que** par l'œuf (ni table d'enchantement, ni villageois, ni livre) ou avec
  `/omnimine inventaire` et l'onglet créatif « Omnimine — Tout se mine ».
- Pour tester vite : `/omnimine inventaire` (la pioche en bois directement), ou `/omnimine oeuf` (l'œuf spécial, à poser).
  Pour tester l'œuf du dragon lui-même : `/omnimine kit`, puis pose un œuf avec
  `/setblock ~2 ~ ~ minecraft:dragon_egg` et mine-le avec la pioche en bedrock.

## 7. Configuration

Fichier `config/omnimine-common.toml` (créé au premier lancement) :

| Option | Défaut | Rôle |
|---|---|---|
| `miningSpeed` | 1.0 | vitesse du minage (2.0 = deux fois plus vite) |
| `boltFreezeSeconds` | 14 | durée d'un éclair figé avant de retomber pour de vrai |
| `boltCaptureRadius` | 64 | rayon autour d'un joueur portant la pioche dans lequel la foudre est capturée |
| `boltNeedsRod` | true | `true` : seule la foudre qui tombe sur un paratonnerre en cuivre est capturée ; `false` : toute foudre proche |
| `dissolveBlocksPerTick` | 2500 | vitesse de dissolution d'une structure minée |
| `sunReturnSeconds` / `moonReturnSeconds` | 90 | retour du Soleil / de la Lune minés |
| `forceNightWithoutSun` | true | sans Soleil, la nuit tombe |
| `terrainDestruction` | true | les pouvoirs détruisent le décor : cratères, tunnels, failles, arrachage de blocs (mets `false` pour ne rien casser) |
| `eggHatchSeconds` | 5 | durée d'éclosion de l'œuf spécial une fois posé |
| `inventoryMineSeconds` | 6 | durée du minage de l'inventaire (clic gauche maintenu) avec la pioche Inventory Breaker |

## 8. Si quelque chose cloche

- **Rouge sur GitHub** : copie les lignes `error:` de l'étape **Compiler** et envoie-les.
- **Une essence est invisible** : ouvre `logs/latest.log` et cherche « impossible de dessiner l'essence en 3D » ; envoie-moi
  les lignes autour (l'affichage 3D se désactive après une erreur pour ne pas faire planter le jeu).
- **Les fissures sur un mob forment une boîte au lieu d'épouser son modèle** : cherche « fissures sur le modele du mob
  impossibles » dans `latest.log` et envoie-moi les lignes autour (le jeu se rabat alors sur une boîte de fissures).
- **Les fissures ne se voient toujours pas sur l'éclair** : dis-moi ton mode graphique (Rapide / Détaillé / Fabuleux) et
  si tu joues avec des shaders ; la foudre se dessine différemment dans ces cas.
- **L'armure ressemble à de la Netherite normale** : la peinture automatique a échoué (cherche « impossible de generer la
  texture d'armure » dans `latest.log`).
- **Une structure se construit de travers ou un bloc manque** : cherche « bloc inconnu dans un plan de structure »
  dans `latest.log` (le bloc est alors remplacé par de la brique de pierre).
- **Ça rame pendant un gros pouvoir** : mets `terrainDestruction = false`, ou envoie-moi ce que tu faisais.
- **L'œuf du dragon se téléporte quand je clique dessus** : il faut tenir la **vraie pioche en bedrock Omnimine** dans la
  main principale. Si ça arrive quand même, dis-moi si tu es en solo ou sur serveur, en survie ou en créatif.
- **Pas de livre Bedrock Breaker dans le coffre de la forge** : le livre s'ajoute à la **première ouverture** du coffre
  (un coffre déjà ouvert avant l'installation du mod n'en a pas). Teste sur un village neuf, ou prends le livre avec
  `/omnimine livre`. Si un village neuf n'en a pas, envoie-moi `logs/latest.log`.
- **Rien ne se passe quand je maintiens le clic dans l'inventaire** : la pioche Inventory Breaker doit être dans la
  **main principale** (case sélectionnée de la barre) et le curseur doit rester sur le panneau de l'inventaire.
- **« dessin des fissures de l'inventaire impossible » dans `latest.log`** : un dessin a échoué ; le mod coupe alors
  ses effets visuels, mais le minage et la mort de fin de vidéo continuent. Envoie-moi les lignes autour.
- **L'inventaire se casse mais je ne meurs pas** : envoie-moi `logs/latest.log` (la mort est déclenchée côté serveur,
  même en solo).

## 9. Ce que j'ai supposé (à me dire si tu veux autre chose)

- La **« forge d'un village »** : j'ai mis le livre Bedrock Breaker dans les coffres des **trois** bâtiments de forge du
  village (forgeron d'armes, forgeron d'outils, armurier), un livre par coffre, à chaque génération du coffre.
- La pioche en bedrock se fabrique avec **3 blocs de bedrock + 2 bâtons** (il en faut donc 3 au lieu d'un seul en v3,
  et plus aucune pioche en diamant dans la recette). Le libraire vend toujours le livre Bedrock Breaker (1 bloc d'émeraude, échange garanti au niveau novice) ;
  l'enchantement s'applique sur pioche en diamant ou netherite (livre / enclume ; pas à la table d'enchantement).
- Miner le bedrock prend ~3,5 s et le bloc va dans l'inventaire ; la pioche en bedrock peut aussi le faire.
- **L'œuf du dragon** : il ne se téléporte pas tant que tu tiens la pioche en bedrock (clic gauche ou droit). Une fois
  miné, il devient l'Œuf spécial ; il n'est plus un œuf du dragon (il ne se téléporte plus jamais).
- **Inventaire** : il se mine avec le clic gauche maintenu sur le panneau, pioche Inventory Breaker en main principale.
  Dans l'inventaire créatif ou un coffre, l'éclatement marche aussi, mais les morceaux sont gris unis (le dessin
  découpé n'existe que pour l'inventaire de survie).
- La mort de fin de vidéo est **réelle** (pas de totem, pas de créatif qui tienne) ; c'est volontaire pour la fin de la vidéo.
- Seuls les 8 mobs demandés se minent ; les autres mobs ne réagissent pas à la pioche.
- Pour les structures, il faut être **accroupi** (sinon le clic gauche mine un bloc normalement) ; la structure doit
  avoir été générée par le jeu (village, avant-poste, manoir, monument, pyramide, temple, forteresse du Nether, bastion,
  cité de l'End, forteresse, cité antique).
- Les structures cheat sont **mes propres constructions** (inspirées des vraies, en matériaux précieux), pas des copies exactes des
  structures du jeu ; elles se posent à 3 blocs devant toi et sont conçues pour tenir en moins de 22 blocs de large.
- Les éclairs se récoltent uniquement quand la foudre d'orage tombe sur un paratonnerre en cuivre (ou sur n'importe
  quoi si tu mets `boltNeedsRod = false`) et que tu portes la pioche à moins de 64 blocs.
- Les objets qui existent dans Minecraft gardent leur forme vanilla, seul le dessin change : épée du Soleil (épée dorée),
  bottes lunaires, armure d'éclair (modèle Netherite, texture générée à l'exécution), pioche en bois Inventory Breaker
  (pioche en bois vanilla). La pioche en bedrock a la silhouette de la pioche vanilla repeinte en noir avec un manche en
  bois ; les structures et les essences sont des **miniatures 3D** (textures de blocs vanilla).
- Tout est calculé côté serveur sauf l'affichage de l'inventaire qui se brise (côté client) : le mod fonctionne aussi
  sur un serveur dédié (installe-le des deux côtés).
