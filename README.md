# 🎨 Colorizer

> Plugin pour les IDE JetBrains qui permet de changer la couleur de **n'importe quel élément du code**
> en quelques clics : mots-clés, chaînes, commentaires, méthodes, champs, numéros de ligne…

![IntelliJ Platform](https://img.shields.io/badge/IntelliJ%20Platform-2024.3%2B-000000?logo=intellijidea)
![Kotlin](https://img.shields.io/badge/Kotlin-2.1-7F52FF?logo=kotlin&logoColor=white)
![JDK](https://img.shields.io/badge/JDK-21-ED8B00?logo=openjdk&logoColor=white)

Fonctionne dans IntelliJ IDEA (Community et Ultimate), WebStorm, PyCharm, Rider, GoLand, PhpStorm…
et pour **tous les langages installés**.

![Colorizer dans l'IDE : pipette sur un mot-clé, menu de choix et fenêtre Colorizer](docs/images/apercu.png)

<sub>Illustration reconstituée à partir de l'interface du plugin (thème « Neon Pink & Mint » avec les mots-clés passés en gras et soulignés).</sub>

---

## ✨ Fonctionnalités

### 🖱️ Cliquer sur un élément pour le recolorer
Dans la fenêtre **Colorizer**, active **« Pick an element in the IDE »**, puis clique n'importe où
dans l'éditeur : un mot du code, un numéro de ligne, la marge, la ligne du curseur, la sélection…
L'élément s'ouvre aussitôt dans la liste, prêt à être modifié.
Si plusieurs couleurs se superposent à cet endroit, un petit menu (*« Which color do you want to change? »*)
te laisse choisir laquelle changer.
Ce clic ne déplace pas le curseur, et `Échap` annule.

### 📋 Fenêtre « Colorizer »
- Tous les éléments colorables, **filtrables par langage** et par recherche.
- Pour chaque élément : couleur du **texte**, **fond**, **effet** (souligné, ondulé, barré, encadré…),
  **gras**, **italique**.
- Les **couleurs de l'éditeur** sont aussi modifiables : numéros de ligne, fond de la marge,
  ligne du curseur, sélection, guides d'indentation…
- Aperçu et application **en direct**.
- Filtre **« Modified only »**, plus les boutons **Reset this element** et **Reset all**.
- Dans la liste, chaque élément s'affiche avec sa couleur actuelle ; un point bleu `●` marque ceux que tu as modifiés.

### 🔍 Clic droit → « Change Color of This Element »
Raccourci `Ctrl+Alt+Shift+C`. Détecte ce qui colore le code sous le curseur (coloration syntaxique
et sémantique) et ouvre directement l'élément.

### 🎭 8 thèmes prêts à l'emploi

![Les 8 thèmes prêts à l'emploi appliqués au même code Kotlin](docs/images/themes.png)

| Fichier | Nom dans la liste | Pour un IDE |
|---------|-------------------|-------------|
| `one-dark.json` | Purple & Green | sombre |
| `rose-fluo-menthe.json` | Neon Pink & Mint | sombre |
| `bleu-turquoise.json` | Blue & Turquoise | sombre |
| `ambre-sauge.json` | Amber & Sage | sombre |
| `orange-or.json` | Orange & Gold | sombre |
| `jaune-vert-fluo.json` | Yellow & Neon Green | sombre |
| `bordeaux-vert-clair.json` | Burgundy & Green (light) | clair |
| `magenta-bleu-clair.json` | Magenta & Soft Blue (light) | clair |

Ces thèmes ne changent **que les couleurs du code** : le fond de l'éditeur, la marge, la ligne du
curseur, la sélection et les numéros de ligne restent ceux de ton thème d'IDE.

### 💾 Import / export JSON
- **Exporter** toutes les couleurs actuelles (un thème complet) ou seulement tes modifications.
- **Importer** un thème `.json` : il est ajouté à la liste, et tu peux remplacer tes couleurs
  ou les fusionner avec celles du thème.

### 🔁 Sauvegarde par thème d'IDE
Tes réglages sont enregistrés **pour chaque thème d'IDE** (Darcula, Light…). Ils sont réappliqués
au démarrage et à chaque changement de thème.

---

## 🚀 Installation

### Depuis le JetBrains Marketplace (le plus simple)
1. **Settings** (`Ctrl+Alt+S`) › **Plugins** › onglet **Marketplace**.
2. Cherche **Colorizer** › **Install**.

La fenêtre **Colorizer** apparaît alors dans la barre latérale droite.

### Depuis les sources

#### Prérequis
| Outil | Version | Remarque |
|-------|---------|----------|
| IDE JetBrains | **2024.3+** | IntelliJ IDEA, WebStorm, PyCharm, Rider… |
| JDK | **21** | Nécessaire seulement pour construire le plugin. |
| Gradle | — | Inutile de l'installer : le wrapper `gradlew` le télécharge. |

Pour installer le JDK 21 : depuis IntelliJ (*File › Project Structure › SDKs › + › Download JDK…*),
ou depuis [adoptium.net](https://adoptium.net). Vérifie ensuite avec `java -version`. Si ce n'est pas
la version 21 qui s'affiche, définis `JAVA_HOME` :

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.x.x-hotspot"   # Windows (PowerShell)
```
```bash
export JAVA_HOME=/chemin/vers/jdk-21                                       # macOS / Linux
```

#### 1. Construire le plugin
```powershell
git clone https://github.com/Rycrem/Colorizer.git
cd Colorizer
.\gradlew.bat buildPlugin        # macOS / Linux : ./gradlew buildPlugin
```
Le premier build télécharge Gradle et IntelliJ 2024.3 (environ 1 Go) : il prend quelques minutes.
Le plugin est généré ici : `build/distributions/colorizer-<version>.zip`.

#### 2. L'installer dans l'IDE
1. **Settings** (`Ctrl+Alt+S`) › **Plugins**.
2. **⚙** › **Install Plugin from Disk…**
3. Choisis le **zip** (sans le décompresser) → **Restart IDE**.

La fenêtre **Colorizer** apparaît alors dans la barre latérale droite.

### Mettre à jour / désinstaller
- **Mise à jour** : depuis le Marketplace, l'IDE propose la nouvelle version tout seul. Depuis les
  sources, reconstruis le plugin puis réinstalle le nouveau zip de la même façon.
  Tes couleurs et tes thèmes importés sont conservés : ils sont stockés dans `codeColorizer.xml`,
  dans la configuration de l'IDE.
- **Désinstallation** : clique d'abord sur **Reset all** dans Colorizer pour retrouver
  tes couleurs d'origine, puis *Settings › Plugins › Colorizer › Uninstall*.

### Problèmes fréquents
| Symptôme | Solution |
|----------|----------|
| `Unsupported class file major version` / `requires Java 21` | Le build n'utilise pas le JDK 21 : définis `JAVA_HOME`. |
| `Could not resolve …` / délai dépassé | Problème de réseau ou de proxy : vérifie l'accès à `services.gradle.org` et `cache-redirector.jetbrains.com`. |
| *Plugin is incompatible* | Ton IDE est antérieur à la version 2024.3 : mets-le à jour. |
| `gradlew: Permission denied` | `chmod +x gradlew` (macOS / Linux) |
| Build incohérent | Supprime `build/` et `.gradle/` (ils seront régénérés), puis relance le build. |

---

## 🧭 Utilisation

![Comment ça marche : choisir un élément, le modifier, appliqué en direct, sauvegardé](docs/images/fonctionnement.png)

1. Ouvre la fenêtre **Colorizer** (barre latérale droite).
2. Choisis un élément, au choix :
   - clique sur **« Pick an element in the IDE »**, puis sur le code ;
   - fais un clic droit sur le code → **Change Color of This Element** ;
   - cherche-le dans la liste (filtre par langage ou recherche).
3. Modifie sa couleur, son style ou son effet : le changement est appliqué immédiatement.
4. Tu peux aussi partir d'un thème prêt à l'emploi : choisis-le dans **Preset theme** en haut de la
   fenêtre → **Apply**. Tes modifications actuelles sont remplacées : clique d'abord sur **Export…**
   pour les garder.

---

## 🧩 Format d'un thème (`.json`)

```json
{
  "name": "Mon thème",
  "dark": true,
  "editor": {
    "CARET_COLOR": "#FF4FA3",
    "LINE_NUMBERS_COLOR": "#5A5A7A"
  },
  "attributes": {
    "TEXT":            { "foreground": "#E4E4F4" },
    "DEFAULT_KEYWORD": { "foreground": "#FF4FA3", "bold": true },
    "DEFAULT_STRING":  { "foreground": "#7CFFB2" },
    "JAVA_KEYWORD":    { "foreground": "#FF0000", "effectType": "WAVE_UNDERSCORE", "effectColor": "#FF0000" }
  }
}
```

| Champ | Rôle |
|-------|------|
| `name`, `dark` | Nom du thème, et s'il est fait pour un thème d'IDE sombre ou clair. |
| `editor` | Couleurs de l'éditeur (`ColorKey`) : curseur, ligne du curseur, sélection, marge, numéros de ligne… |
| `attributes` | Couleurs du code (`TextAttributesKey`) : `foreground`, `background`, `effectType`, `effectColor`, `bold`, `italic`. |

- Les clés `DEFAULT_*` s'appliquent à **tous les langages** ; une clé précise (ex. `JAVA_KEYWORD`)
  ne vise qu'un seul langage. Le nom exact d'une clé s'affiche quand tu la cherches dans Colorizer.
- Une couleur absente du fichier garde la valeur du thème actuel.
- Exemples complets : [`src/main/resources/presets/`](src/main/resources/presets/).

---

## 🗂️ Structure du projet

```
.github/workflows/plugin.yml            # Build à chaque PR, publication sur le Marketplace
docs/images/                            # Images du README
src/main/
├── kotlin/com/codecolorizer/
│   ├── CodeColorsPanel.kt              # Fenêtre « Colorizer » (liste, éditeur, thèmes, pipette)
│   ├── CodeColorsToolWindowFactory.kt  # Déclaration de la fenêtre
│   ├── ColorEntries.kt                 # Catalogue des éléments colorables
│   ├── ColorOverridesService.kt        # Stockage et application des couleurs (par thème d'IDE)
│   ├── ElementPicker.kt                # Détection de l'élément cliqué + mode pipette
│   ├── ChangeColorAtCaretAction.kt     # Action du clic droit
│   ├── ThemeData.kt                    # Thèmes : lecture / écriture JSON, thèmes prêts à l'emploi
│   └── Lifecycle.kt                    # Réapplication au démarrage et au changement de thème
└── resources/
    ├── META-INF/plugin.xml             # Déclaration du plugin (+ pluginIcon.svg)
    └── presets/*.json                  # Thèmes prêts à l'emploi
```

---

## 🛠️ Développement

```powershell
.\gradlew.bat runIde        # lance un IntelliJ de test avec le plugin
.\gradlew.bat buildPlugin   # génère le zip dans build/distributions/
```

Pour ajouter un thème prêt à l'emploi : crée un fichier `.json` dans `src/main/resources/presets/`,
puis ajoute son nom à la liste `FILES` de `ThemePresets` (dans `ThemeData.kt`).

### Publication
Le workflow `Plugin` construit le plugin à chaque *pull request*. Sur `main`, si la `version` de
`build.gradle.kts` est nouvelle (pas encore de tag `vX.Y.Z`), il publie le plugin sur le
JetBrains Marketplace puis crée le tag. Pour publier, il suffit donc de monter la version dans la PR.

Les contributions sont bienvenues : ouvre une *issue* ou une *pull request*.
