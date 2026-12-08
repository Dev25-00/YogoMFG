# Changelog — YogoMFG

## 0.8.0 beta

- **Réglages du mod** (`yogomfg.py`, bouton « ⚙ Réglages du mod » dans la fiche du jeu) : le joueur choisit les options
  du mod au lieu de valeurs fixes. Chaque option a un titre, une phrase courte et une explication détaillée qui se déplie
  (bouton « ⓘ Explication »), avec les mesures publiées par l'auteur du mod. Les valeurs recommandées (★) sont
  sélectionnées par défaut ; « Remettre les recommandés » y revient. Les réglages valent pour tous les jeux et
  s'appliquent au prochain « Optimiser » ou « Mettre à jour l'optimisation » (le mod lit son INI au lancement du jeu).
- Options proposées, uniquement avec les valeurs que le mod accepte (une valeur invalide y coupe la fonction) :
  - images affichées visées : 60, 90, **120**, 144 ou fréquence de l'écran (comportement d'avant). Elle devient le
    plafond FPS du profil NVIDIA du jeu et la cible du calcul du multiplicateur ;
  - Frame Generation `[DLSSG] Mode` : Quality ou **Performance** (calcul INT8 « 2:4 sparse », moins de VRAM) ;
  - `[DLSSG] Preset` : **A**, B (HUD recomposé) ou C (FG Lite, 30 à 54 % de calcul en moins par image générée) ;
  - `[DLSSG] Optimized` : **1** (identique à NVIDIA), 2 ou 3 ;
  - `[SuperResolution] Mode` : Off, **Auto-PERF** (≈ +10 % de FPS en DLSS Performance) ou Auto-INT8 ;
  - `[RayReconstruction] Mode` : Off, **Performance** (≈ +15 % d'images réelles en path tracing) ou Mixed ;
  - `[Debug] ToggleOfficialKey` : Off, **F10**, F9 ou Fin — bascule en pleine partie la Super Résolution et la Ray
    Reconstruction entre la version accélérée du mod et la version NVIDIA, pour comparer sans redémarrer ;
  - `[Debug] DebugHud` : **Off** ou On (mode actif et temps de calcul affichés dans l'image ; Off en stream car OBS le
    capture).
  Les défauts visent une RTX 20/30 de 8 Go qui streame : VRAM économisée et FPS réels gagnés sur SR et RR, image de la
  Frame Generation inchangée (A, niveau 1).
- Mod embarqué : **0.4.3-bugfix2** (release de sdli1995 du 2026-12-06) à la place de la 0.4.3. Il répare la stabilité
  du mode `Performance` de la Frame Generation et le chargement du backend à côté d'OptiScaler. SHA-256 du zip vérifié
  (`032735C063D372D52961CA4583D449FA2F800BE74D5D6373DA3EE9B574BC0860`). Les jeux équipés du 0.4.3 sont reconnus et
  proposés à la mise à jour.
- `core/inimaker.py` : `OPTIONS`, `clean_opts` (toute valeur inconnue reprend le défaut), `fps_cap`, `make(mult, opts)`.
  Source des valeurs : l'INI d'usine et le configurateur livrés dans le zip du mod (la documentation du dépôt GitHub du
  mod est plus ancienne et ne les cite pas encore).

## 0.7.9 beta

- **Sélecteur de proxy** (`yogomfg.py`, `core/installer.py`) : le proxy DLL utilisé par le jeu est affiché dans la
  fiche du jeu avec un bouton « Changer » qui cycle à travers les proxys compatibles (détectés depuis les imports PE
  du `.exe`). La préférence est enregistrée dans `proxy_override` dans la config ; « Optimiser » l'applique.
  Si le proxy sélectionné diffère de celui installé, le bouton passe en « Mettre à jour » automatiquement.
- **Badge d'état du mod** : indicateur « ✓ Mod actif », « ⚠ Mod inactif depuis N j » ou « ⚠ Mod jamais chargé »
  basé sur la date du log `dlssg_sm86.log` comparée à la date du manifeste d'installation. Aide à diagnostiquer
  un proxy qui ne charge pas et invite à en essayer un autre.
- `core/installer.py` : `available_proxies(exe_path)` retourne les proxys dans l'ordre de préférence filtrés par
  les imports PE du jeu ; `mod_load_status(exe_path)` compare log vs manifeste (lecture seule).

## 0.7.8 beta

- **Détection du bon exe pour Cyberpunk 2077** (`core/steam.py`) : `scc.exe` (compilateur REDmod, 124 Mo) était
  sélectionné avant `Cyberpunk2077.exe` (63 Mo) car le tri se fait par taille décroissante. Les dossiers `redmod`
  sont désormais exclus du scan. Cyberpunk est maintenant installé dans `bin\x64\` avec `dbghelp.dll` comme attendu.

## 0.7.7 beta

- Mod embarqué : **0.4.3** (release de sdli1995 du 2026-12-03) à la place de la 0.4.2. Remplacement direct :
  `version.dll`, les cinq proxys de `alternatives\`, `dlssg_sm86.ini` et les DLL de `dlssg_sm86\` (backend, noyaux FG,
  super-résolution, XeSS-FG). Le SHA-256 du zip correspond à l'empreinte publiée par la release
  (`ABC7EA3813D95558D6D46F5618145D35E413D897F61409E507E5EA951C009560`).
- Nouveautés du mod 0.4.3 : `[DLSSG] Mode=Quality|Performance` (Performance = INT8 2:4 sparse, moins de VRAM) ;
  `[SuperResolution] Mode=Auto-PERF|Auto-INT8` (~10 % de FPS en plus selon l'auteur) ; `[RayReconstruction]
  Mode=Performance|Mixed` (exige pilote R580+). YogoMFG écrit `Mode=Off` pour SuperResolution et RayReconstruction :
  pas de changement de comportement visible par l'utilisateur. Les noyaux FG passent de ~295 Mo à ~31 Mo.
- `core/inimaker.py` : section `[RayReconstruction]\nMode=Off` ajoutée dans l'INI généré (clé ajoutée à ALLOWED).
- Les jeux déjà optimisés avec 0.4.2 reçoivent le badge « OPTI DISPO » au prochain démarrage et se mettent à jour
  en un clic (comportement inchangé depuis 0.7.6).
- **Proxy forcé pour Cyberpunk 2077** (`core/installer.py`) : `KNOWN_PROXY = {"cyberpunk2077.exe": "dbghelp.dll"}`.
  Mesuré sur 10 sessions avec Cyberpunk 2.31 : le mod ne se chargeait pas avec `version.dll` (aucun log) ;
  `dbghelp.dll` fonctionnait à chaque fois. `pick_proxy` consulte `KNOWN_PROXY` avant l'analyse des imports PE.

## 0.7.6 beta

- Mod embarqué : **0.4.2** (release de sdli1995 publiée par Coldwood1026 le 2026-11-14) à la place de la 0.4.1. Remplacement
  direct : `version.dll`, les cinq proxys de `alternatives\`, `dlssg_sm86.ini` et les DLL de `dlssg_sm86\` (backend,
  noyaux FG, super-résolution, XeSS-FG). Le runtime NVIDIA `nvngx_dlssg.dll` (310.9.16) est inchangé. Le SHA-256 du zip
  correspond à l'empreinte publiée par la release.
- Les nouveautés de la 0.4.2 concernent le moteur XeSS-FG (RTX 50, vecteurs de mouvement avec jitter, 4K, `UseHudless`).
  YogoMFG écrit `Engine=DLSS` : pas de gain attendu sur le chemin DLSS-G, seulement les binaires à jour.
- **Mise à jour des jeux déjà optimisés.** Au démarrage, YogoMFG compare le proxy et tous les fichiers de `dlssg_sm86\`
  de chaque jeu optimisé avec le mod embarqué (`installer.mod_current`). Un jeu en retard reçoit le badge « OPTI DISPO »
  sur sa jaquette, une ligne dans la console, et son bouton devient « Mettre à jour l'optimisation » : un clic réinstalle
  les fichiers (l'original déjà sauvegardé reste sauvegardé) et garde le multiplicateur.
- **Version du mod reconnue** (`core/modversion.py`) : le mod n'écrit aucun numéro dans le jeu, donc la DLL proxy est
  reconnue par son SHA-256 (0.4.0, 0.4.1 et la version embarquée). La fiche du jeu affiche « mod 0.4.1 », et la console
  indique « mod 0.4.1 dans ce jeu, YogoMFG embarque le 0.4.2 ». Une DLL inconnue n'est jamais présentée comme une version.
- **Recherche de nouvelle version** (`core/updatecheck.py`, une requête GitHub en lecture seule, rien d'envoyé) : une
  nouvelle version de YogoMFG ouvre une question (une seule fois par version) menant à la page de la release ; une
  nouvelle release du mod de sdli1995 plus récente que celle embarquée est signalée dans la console. Aucun
  téléchargement ni installation automatique.
- Correction : le test « à jour » comparait toujours à `version.dll`, même pour un jeu équipé d'un autre proxy (`winmm.dll`…).
- Jamais lancé en jeu par l'assistant : à confirmer sur une session réelle (format des journaux, multiplicateur obtenu).

## 0.7.5 beta

- Le multiplicateur recommandé ne se bloque plus sur la valeur imposée par un plafond de FPS. La Frame Generation est
  dynamique : elle réduit le nombre d'images générées pour tenir le plafond. Les images réelles mesurées valaient donc
  « plafond divisé par le multiplicateur », et s'y fier bouclait — un plafond de 120 avec x5 donne 24 images réelles,
  d'où une base mesurée à 24, d'où x5 recommandé à nouveau, indéfiniment. Mesuré sur CONTROL Resonant : le débit
  affiché restait collé à 120,0 images par seconde (119,8 au 10e centile, 120,1 au 90e) pendant que le rendu allait de
  24 à 60 selon le nombre d'images générées.
- Nouveau signal : la capacité démontrée du moteur. Pour chaque nombre d'images générées tenu au moins vingt secondes,
  on retient la médiane des images réelles, et on garde la meilleure. Sur la même session, cent trente-sept secondes à
  une seule image générée ont donné 58,8 images réelles, là où la base basse annonçait 24. Le plan se fonde sur cette
  capacité dès qu'un plateau d'affichage est détecté. Garde-fou : cette valeur ne dépasse la base basse que si
  plusieurs nombres d'images générées ont été tenus, donc un jeu réellement limité à 24 images réelles ne change pas
  de comportement.
- Aucun plafond prouvé n'est plus enregistré quand la session est restée sur le plafond de FPS que YogoMFG a lui-même
  écrit, à cinq pour cent près. Sans cela, le x5 obtenu sous un plafond de 120 passait pour une limite du jeu et le x6
  aurait été grisé à tort.

## 0.7.4 beta

- La DLL proxy est maintenant choisie d'après la table d'imports du jeu, et non plus fixée à `version.dll`.
  Un jeu qui n'importe pas `version.dll` ne chargeait rien du tout : sans le mod, le jeu voyait sa vraie carte
  RTX 20/30 et ne proposait même plus la Frame Generation NVIDIA, seulement AMD FSR. C'était le cas de
  CONTROL Resonant, qui importe `winmm.dll`, et de Crimson Desert.
- Les DLL neutres sont préférées (`version`, `winmm`, `dinput8`, `dbghelp`) et les DLL graphiques
  (`dxgi`, `d3d12`) ne servent qu'en dernier recours : un proxy graphique qui reforwarde mal casse le rendu
  entier, pas seulement la génération d'images.
- Le proxy réellement posé est mémorisé par jeu, donc « Retirer et restaurer » enlève la bonne DLL.

## 0.7.3 beta

- Au démarrage, les boutons restent cliquables. Le calibrage qui relit les sessions mesurées prenait le verrou de
  l'interface sans afficher d'écran de chargement : pendant tout ce temps, Optimiser tous les jeux, Retirer de tous les
  jeux, Retirer et restaurer, Ré-optimiser et le changement de langue ne répondaient pas, sans rien indiquer à l'écran.
  Le calibrage utilise maintenant son propre état et ne gèle plus rien.
- Le calibrage de démarrage ne lit plus le profil NVIDIA qu'une seule fois pour tous les jeux, au lieu d'un export du
  pilote par jeu. Avec six jeux optimisés, c'était six lancements de nvidiaProfileInspector à la suite.
- Si l'utilisateur lance Optimiser ou Retirer pendant le calibrage, celui-ci abandonne ses résultats au lieu d'écrire
  par-dessus la nouvelle configuration.
- Une erreur imprévue pendant une tâche de fond ne gèle plus l'application. L'écran de chargement était laissé en place
  définitivement : plus aucun bouton ne répondait jusqu'à la fermeture. L'erreur est désormais écrite dans la console et
  l'interface est rendue.

## 0.7.2 beta

- Retirer de tous les jeux et Optimiser tous les jeux libèrent toujours l'interface à la fin, même après une erreur :
  l'écran de chargement ne reste plus bloqué et la langue redevient cliquable.
- Retirer de tous les jeux : un jeu dont les fichiers sont restaurés perd son bandeau YOGOMFG même si l'annulation du
  profil NVIDIA échoue ; cet échec est affiché séparément dans la console.
- Le filtre des jeux ignore 3DMark et ses exécutables de benchmark.

## 0.7.1 beta

- Bouton Ré-optimiser reste cliquable pour modifier une optimisation déjà appliquée.
- Le multiplicateur choisi en mode Manuel n'est plus réduit par le plafond mesuré automatiquement.

## 0.7.0 beta

- Le plafond prouvé d'un jeu (ex. x4 pour Resident Evil Requiem, plugin DLSS-G 2.8.0) est lié à la version du plugin :
  si le jeu est mis à jour avec un autre plugin, le plafond est oublié et x5/x6 sont de nouveau proposés.
- Mode Manuel = liberté dans le jeu : xN devient un PLAFOND (INI du mod) et le pilote n'impose plus de multiplicateur ;
  le joueur choisit de x2 à xN dans le menu du jeu. Un multiplicateur imposé par une optimisation précédente est retiré.
  En Recommandé, le pilote impose toujours le multiplicateur calculé (nécessaire pour les jeux dont le menu plafonne).
- Deux modes au-dessus d'Optimiser : « Recommandé » (calcul automatique, par défaut) et « Manuel » (le joueur choisit
  x3, x4, x5 ou x6, borné au plafond prouvé du jeu). Le plafond FPS, G-Sync/FreeSync et le profil NVIDIA restent réglés
  automatiquement dans les deux modes. En Manuel, une ligne rappelle le coût VRAM de la génération d'images
  (environ +0,5 Go en 1440p, le même de x3 à x6) et ce qui change vraiment : moins d'images réelles.
- Le plafond FPS réglé par le joueur (« Nombre maximal d'images par seconde » de l'application NVIDIA, profil du jeu ou
  global) est respecté : la cible devient le plus petit des deux entre ce plafond et « fréquence − 3 ». La fiche l'annonce
  dès la sélection du jeu. YogoMFG distingue sa propre valeur écrite de celle du joueur.
- Retirer liste chaque fichier supprimé ou restauré, et la jaquette perd son bandeau YOGOMFG tout de suite (avant, il
  restait affiché jusqu'au redémarrage).
- Écran de chargement pendant Optimiser et Retirer : la liste des jeux et la fiche sont couvertes (spinner + message),
  rien d'autre n'est cliquable ; la langue et les Options logiciel attendent la fin.
- Le bouton devient « ✓ Déjà optimisé » (grisé) quand le jeu a déjà YogoMFG au bon multiplicateur, et la jaquette porte un
  bandeau vert « ✓ YOGOMFG ».
- Plus d'écriture silencieuse au démarrage : quand la dernière partie mesurée permet un meilleur multiplicateur, YogoMFG le
  propose (« ✨ Optimisation disponible (xN) » sur le bouton, bandeau ambre « ✨ OPTI DISPO » sur la jaquette) ; un clic l'applique.
  Après Optimiser, un message invite à jouer 5 minutes pour obtenir cette proposition.
- La liste n'affiche plus que les jeux qui contiennent la Frame Generation DLSS (`sl.dlss_g.dll` ou `nvngx_dlssg.dll`).
  Un jeu déjà optimisé reste visible pour pouvoir le retirer.
- Plus de bouton « Analyser » : la session est analysée en interne au clic suivant sur Optimiser (ou au démarrage)
  et le multiplicateur est recalibré tout seul. « Exporter le rapport » passe dans les Options logiciel.
- Le choix du proxy disparaît des Options logiciel : le mod est toujours posé en `version.dll`.
- Upscalers : nouveau bouton « Tout mettre à jour ». Pendant une mise à jour, tous les boutons (installer, restaurer,
  bibliothèque) sont grisés à l'écran jusqu'à la fin, au lieu de rester cliquables en apparence.

YogoMFG devient une application en un clic. La fiche du jeu n'a plus que deux grands boutons, « Optimiser ce jeu » et
« Retirer et restaurer », et une ligne de résultat (par exemple « x3 · 59 images calculées → 177 affichées »). Le
choix du multiplicateur, de la cible FPS, de la fréquence de l'écran, du préréglage DLSS-G, des options du mod et le
préréglage NVIDIA global ont disparu de l'interface : tout est décidé automatiquement. Cliquer « Optimiser » vaut
accord : il n'y a plus de fenêtre de confirmation, mais chaque écriture reste relue, affichée dans la console et
annulée par « Retirer et restaurer ».

- **Mod 0.4.1** (release de sdli1995 publiée par Coldwood1026). Pilote NVIDIA R580 ou plus récent exigé par le mod.
  Le fichier `dlssg_sm86.ini` ne contient plus que des clés valides avec des valeurs fixes et sûres : image identique au
  runtime officiel NVIDIA (`Optimized=1`, `Preset=A`), mesure de la session toujours active (`FrameTiming=1`),
  super-résolution du mod coupée. Les clés inventées des versions précédentes (HudFix, VBlankSync, INT8Boost) et le
  réglage avec pertes `Optimized=2` sont supprimés.
- **Multiplicateur automatique, de x3 à x6** (le x2 est laissé à la Frame Generation FSR d'AMD). La cible est la
  fréquence de l'écran le plus rapide, 3 FPS en dessous sur un écran G-Sync / FreeSync ; c'est aussi le cap FPS du
  profil du jeu. La première fois, le multiplicateur vise environ 55 images réelles par seconde (180 Hz → x3,
  240 Hz → x4, 360 Hz → x6). Ensuite YogoMFG se calibre sur la session mesurée : il prend le plus petit multiplicateur
  qui atteint la cible avec le nombre d'images réelles que la carte tient sans faiblir, respecte un plafond de FPS posé
  par le jeu ou l'utilisateur, ne dépasse jamais le maximum prouvé du jeu, et prévient en une ligne quand le jeu
  tomberait sous 45 images réelles (30 sur les cartes d'entrée de gamme). Le recalibrage se fait au clic suivant sur
  « Optimiser » ou au démarrage suivant de YogoMFG.
- **Profil NVIDIA** : dans le profil du jeu, cap FPS, G-Sync / FreeSync et nombre d'images générées ; dans le profil
  global, seulement le plafond de la Frame Generation (jusqu'à x6) et G-Sync / FreeSync en plein écran et fenêtré,
  jamais un multiplicateur imposé. Les valeurs globales d'origine sont sauvegardées avant la première écriture et
  remises quand plus aucun jeu n'utilise YogoMFG. Ré-optimiser un jeu ne remplace plus les valeurs d'origine mémorisées
  par les nôtres, et le retour arrière d'un jeu ne touche plus aux autres jeux.
- **Sauvegarde et restauration vérifiées** : avant d'écrire, chaque fichier du jeu qui serait écrasé est déplacé dans
  `YogoMFG_backup\` à côté du `.exe`, avec un `manifest.json` (chemin, SHA-256, remplacé ou ajouté). « Retirer et
  restaurer » supprime ce qui a été ajouté, remet chaque fichier remplacé, vérifie son SHA-256, supprime la sauvegarde
  et annule les réglages NVIDIA du jeu, sans passer par Steam. Les installations 0.6.x (fichiers `.yogobak`) sont
  reconnues et restaurées. Rien n'est touché si le jeu est lancé.
- **Analyse** : lecture des nouveaux journaux du mod 0.4.1 (`dlssg_sm86.log` et `frame_timing.txt`) ; les menus, pauses
  et cinématiques sont écartés des mesures.
- **README** : correction d'une erreur. Le mod n'est pas open source : ce sont des binaires tiers fermés. Les contrôles
  faits avant de l'embarquer (empreinte SHA-256, Microsoft Defender, signatures) et leur limite sont expliqués.

## 0.6.2 beta

- **Correctif majeur** : pour un jeu dont le profil NVIDIA est celui d'origine (ex. God of War Ragnarök), YogoMFG créait un
  profil « GoWR » que le pilote ignorait : cap FPS, G-Sync et multiplicateur n'étaient pas appliqués. L'appli interroge
  maintenant le pilote pour trouver le vrai profil du jeu, et relit après écriture avant de dire « appliqué ».
- Plus de grisage deviné d'après la version du plugin (faux : God of War 2.4.15 fait x6). L'appli **mesure** le
  multiplicateur obtenu en session, l'affiche (« dernière mesure : x4 ») et ne grise que ce qui est prouvé impossible.
- README : tableau des jeux testés.

## 0.6.1 beta

- Jeux dont le plugin DLSS-G plafonne à x4 (ex. Resident Evil Requiem) : **x5 et x6 sont grisés**, avec un message clair ;
  le multiplicateur est ramené au maximum possible au lieu de rester sur un choix sans effet.
- La suggestion « conseillé » ne dépasse plus le plafond du jeu.

## 0.6.0 beta

- Première version de test publique : x2 à x6 sans réinstaller, cap et G-Sync dans le profil du jeu, détection
  G-Sync/FreeSync (V-Sync jamais forcé sur un écran variable), sonde matérielle, analyse des saccades.
- **Bouton « Exporter le rapport »** (Analyser) : un .zip avec réglages, logs et résumé machine, sans nom d'utilisateur.
- Numéro de version affiché ; licences tierces dans `legal\`.
- 7 langues avec drapeaux (bouton globe), bouton Ko-fi, fenêtre « À propos » avec crédits (mod original : sdli1995).
- Textes et conseils alignés sur **x6** (plus de « x4 » en vitrine) ; x6 proposé d'office si le plugin du jeu le permet.
- README refait (EN + FR) : mission non lucrative, crédits, feuille de route (Frame Generation pour les jeux sans FG).

## 0.5.10

- Sonde : avertit quand la carte tourne en PCIe x4 (ou moins) au lieu de x16 en charge.

## 0.5.9

- Sécurité : un jeu sans profil NVIDIA n'écrit plus le multiplicateur dans le profil GLOBAL (il serait imposé à tous les jeux).

## 0.5.8

- **Changement rapide du multiplicateur** (x2…x6) sur la fiche du jeu : une seule écriture dans le profil NVIDIA du
  jeu, sans réinstaller. Le plafond du mod reste à x6 quand le pilote impose le multiplicateur.

## 0.5.7

- **Sonde de session** (case « Mesurer la session », puis bouton Launch) : enregistre GPU (puissance, mémoire vidéo,
  températures, limites actives, lien PCIe) et chaque cœur du processeur ; l'Analyser explique les chutes de wattage
  en mots simples (mémoire vidéo pleine, chaleur, limite de puissance, un cœur CPU à fond). Export `probe_last.csv`.
- Preset DLSS-G « B » (HUD plus propre) proposé ; case « Image de référence » (réglage le plus fidèle).

## 0.5.6

- **Jaquettes de secours** : API officielle du magasin Steam (jeux récents), anciens liens CDN, cache local de la
  bibliothèque Steam, puis bannière recadrée en carte. Les échecs sont mémorisés 12 h. Plus de jaquette manquante.

## 0.5.5

- **G-Sync / FreeSync détectés automatiquement** (plage de fréquences de l'écran lue dans son EDID). Avec un écran
  variable, YogoMFG ne force JAMAIS la synchronisation verticale ; l'option V-Sync n'apparaît que sans G-Sync/FreeSync.
  Appliquer un preset sans V-Sync remet le V-Sync d'origine si YogoMFG l'avait forcé.
- Le cap FPS et G-Sync du bouton « Panneau NVIDIA » s'écrivent dans le profil du JEU seulement (plus dans le global).
- Analyse : détecte un jeu limité par le processeur (GPU < 90 %) et des FPS réels figés (limiteur / V-Sync).
- Rappel dans l'écran simple : avec le multiplicateur imposé, ne change pas la Frame Generation dans le jeu.
- Correctif : chemin périmé de Profile Inspector (dossier temporaire du .exe) ; le NPI intégré est retrouvé.

## 0.5.3

- Liste des jeux en **grille de jaquettes** (sans noms ; nom au survol), boutons « Ajouter un dossier de jeux » et
  « Importer un jeu ». Jaquette générée si le jeu n'en a pas.
- Écran **simple** : un seul choix (multiplicateur x2…x6, valeur conseillée affichée) ; tout le reste dans « Avancé ».
  Textes réécrits en phrases courtes.
- **Mesure de session** (option Avancé) : lit les vrais FPS et l'utilisation GPU et explique en clair si la carte
  est saturée ou si un plafond limite (ex. 97 FPS en x6 = 16 images réelles).
- **Garde-fou** : pas de (ré)application si une config modifiée à la main existe, si un autre mod de FG est présent,
  si le jeu est lancé (fichier utilisé) ou si une autre DLL proxy est déjà installée. Une config YogoMFG ou d'usine
  est écrasée sans risque.
- Profils NVIDIA : toute écriture relit puis complète le profil (l'import NPI remplace sinon). Restauration de
  l'état d'origine vérifiée.
- Fenêtre plus grande et centrée.

## 0.5.0

- Interface sur une seule page : jeux Steam + chargement manuel, modal Options & Appliquer dans la fenêtre,
  statut d'installation par jeu, bouton Retirer (restaure les fichiers d'origine).
- Multiplicateur x2 à x6 choisi librement, imposé par jeu via le profil NVIDIA (clé « Override DLSSG multi-frame
  count »), sans toucher aux autres jeux ; réversible. Lecture du multiplicateur réellement créé dans l'Analyser.
- Détection des plugins DLSS-G, des autres mods de FG (OptiScaler, dlssg-to-fsr3, DLSS Enabler) et des anti-cheats.
- Avertissement anti-cheat / jeux en ligne (écran d'installation, premier lancement, confirmation avant d'appliquer) ;
  texte multilingue dans ANTICHEAT.md.
- Cap FPS NVIDIA écrit dans le vrai profil global (« Base Profile »).
- Installeur Windows (Inno Setup) et .exe portable ; données dans %LOCALAPPDATA%\YogoMFG.

## 0.4.0 — première version

Première version jouable : interface graphique qui applique le mod DLSS Frame Generation x4
(RTX 20/30) à un jeu Steam et optimise les réglages pilote selon la cible FPS.

- Stepper en 7 étapes : accueil, détection machine, choix du jeu, qualité d'upscaling, cible
  FPS & écran, application, analyse de session.
- Liste automatique des jeux Steam (toutes bibliothèques) avec jaquettes, détection du .exe de
  rendu et du support Frame Generation.
- Installation du mod à côté du .exe (version.dll + `dlssg_sm86.ini` généré + dossier), avec
  sauvegarde des fichiers remplacés. INI pré-réglé pour RTX 3070 (x4, Optimized 2, CatmullRomWarp,
  SuperResolution INT8).
- Panneau NVIDIA automatique via nvidiaProfileInspector inclus : cap « Max Frame Rate », et
  activation du VRR (G-Sync/FreeSync) en plein écran **et** fenêtré. IDs tirés du Reference.xml
  officiel. Sauvegarde des profils + bouton d'annulation.
- Détection des moniteurs et changement du taux de rafraîchissement depuis l'application.
- Mise à jour directe des DLL d'upscaling (DLSS / FSR / XeSS) dans le jeu.
- Analyse des logs du mod après une session : FPS et temps GPU réels, puis recommandations
  guidées pour atteindre la cible FPS ou améliorer l'image.
- Configuration globale + réglages par jeu. Interface bilingue FR/EN, thème noir/gris + vert Yogo.
- Packaging en .exe autonome (PyInstaller).

Limites connues : le mode DLSS (Qualité/Performance) est recommandé, pas forcé (réglage interne au
jeu). V-Sync et gestion de l'alimentation sont conseillés, pas écrits automatiquement.
