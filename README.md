# Le Labyrinthe — Jeu Roblox (inspiré du film The Maze Runner, 2014)

## Contenu du fichier `LeLabyrinthe.rbxlx`

| Emplacement | Objet | Rôle |
|---|---|---|
| `ServerScriptService > MapGen` | Script | Génère le Bloc (cabane, jardins, puits, feu, hammacs, cimetière, réserve) + le labyrinthe procédural (~2 600 murs, seed aléatoire par serveur) + les 4 portes |
| `ServerScriptService > DayNightCycle` | Script | Cycle jour (8 min) / crépuscule / nuit (4 min) / aube, ambiance du film (brouillard, teintes, ciel étoilé) |
| `ServerScriptService > MazeDoors` | Script | Les 4 portes coulissent dans les murs, alarme 60 s avant la fermeture |
| `ServerScriptService > GrieverAI` | Script | 3 Grievers par nuit, patrouille + poursuite par PathfindingService, attaque au contact |
| `ReplicatedStorage > Modules > Config` | ModuleScript | **Toute la tuning** (durées, dégâts, dimensions, seed fixe…) |
| `StarterGui > HUD` | ScreenGui | Affichage phase + numéro du jour |
| `Workspace > Labyrinthe / Bloc / Grievers` | Models | Remplis automatiquement au lancement du serveur |

## Installation

1. Ouvre **Roblox Studio** → `Fichier > Ouvrir depuis un fichier…` → sélectionne `LeLabyrinthe.rbxlx`.
2. Dans **Lighting**, règle `Technology` sur **Future** (un seul clic, impossible à faire par script).
3. Appuie sur **Play** (F5). La map se génère en quelques secondes — regarde la fenêtre Output :
   - `[MapGen] Seed du labyrinthe : …`
   - `[Labyrinthe] Cycle jour/nuit démarré — Jour n°1`
4. Passe par une des 4 portes avant le crépuscule… et sors avant l'alarme.

## Tester rapidement

Dans `Config`, mets temporairement :
```lua
DureeJour = 20, DureeNuit = 15, DureeTransition = 5,
```
Tout le cycle (portes + grievers) défile en moins d'une minute. Remets `480 / 240 / 60` ensuite.

## Prochaines étapes (systèmes restants)

1. Rôles / métiers (Runner, Jardinier, Médic…)
2. Cartographie + maquette 3D dans la Salle des Cartes
3. Code de sortie (8 fragments) + Griever Hole + fin du film (falaise / laboratoire)
4. Stats de survie (faim, soif, endurance) + inventaire/craft
5. DataStore + leaderstats
6. Déplacement des sections du labyrinthe (comme la révélation du film)

## Sons

Les portes utilisent un son par défaut de Roblox (`rbxasset://sounds/electronicpingshort.wav`).
Remplace les `SoundId` dans `MapGen` (création des portes) par de vrais sons du catalogue
(grincement de pierre, alarme, screech de Griever).
