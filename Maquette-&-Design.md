<html><body>
<!--StartFragment--><html><head></head><body><h1>🎨 Maquette &amp; Design</h1>
<hr>
<h2>Maquette Figma</h2>
<p>Avant de commencer le développement, une maquette fonctionnelle de l'application a été réalisée sur <strong>Figma</strong>. Elle a servi de référence visuelle tout au long du projet.</p>
<p>Les fichiers de la maquette sont disponibles dans le dossier <a><code>maquette_figma/</code></a> du dépôt.</p>
<h3>Aperçus</h3>
<p><strong>Vue principale de l'application</strong></p>
<p><img src="../maquette_figma/app.png" alt="Maquette KaliFit"></p>
<p><strong>Vue des pop-ups / modales</strong></p>
<p><img src="../maquette_figma/pop_up.png" alt="Maquette KaliFit — pop-up"></p>
<hr>
<h2>Logo</h2>
<p>Le logo de KaliFit a été créé avec <strong><a href="https://draw.io">draw.io</a></strong> (aussi connu sous le nom diagrams.net).</p>
<p>Il est fourni en deux résolutions pour répondre aux exigences du manifeste PWA :</p>

Fichier | Dimensions | Usage
-- | -- | --
images/logo-192.png | 192 × 192 px | Icône PWA standard
images/logo-512.png | 512 × 512 px | Icône PWA haute résolution / splash screen


<p>Ce choix de navigation respecte les <strong>guidelines UX mobiles</strong> et facilite l'utilisation en mode PWA installée.</p>
<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html># 🎨 Maquette & Design

---

## Maquette Figma

Avant de commencer le développement, une maquette fonctionnelle de l'application a été réalisée sur **Figma**. Elle a servi de référence visuelle tout au long du projet.

Les fichiers de la maquette sont disponibles dans le dossier [`maquette_figma/`](../maquette_figma/) du dépôt.

### Aperçus

**Vue principale de l'application**

![Maquette KaliFit](../maquette_figma/app.png)

**Vue des pop-ups / modales**

![Maquette KaliFit — pop-up](../maquette_figma/pop_up.png)

---

## Logo

Le logo de KaliFit a été créé avec **[[draw.io](https://draw.io/)](https://draw.io)** (aussi connu sous le nom diagrams.net).

Il est fourni en deux résolutions pour répondre aux exigences du manifeste PWA :

| Fichier | Dimensions | Usage |
|---|---|---|
| `images/logo-192.png` | 192 × 192 px | Icône PWA standard |
| `images/logo-512.png` | 512 × 512 px | Icône PWA haute résolution / splash screen |

---

## Identité visuelle

### Nom

**KaliFit** — contraction de :
- *Kalos* (καλός) : beauté, perfection en grec ancien
- *Fit* : fitness, performance physique

### Thèmes

KaliFit propose deux thèmes visuels configurables depuis les paramètres :

| Thème | Description |
|---|---|
| ☀️ Clair | Interface lumineuse, fond blanc |
| 🌙 Sombre | Interface sombre, réduit la fatigue oculaire |

Les thèmes sont implémentés via des **variables CSS**, ce qui permet une bascule instantanée sans rechargement de page.

### Couleur secondaire

L'utilisateur peut personnaliser la couleur d'accentuation de l'interface (boutons, indicateurs, graphiques) depuis les **Paramètres**. La couleur choisie est sauvegardée dans le `localStorage`.

---

## Design system

KaliFit utilise un système de variables CSS pour assurer la cohérence visuelle entre les deux thèmes :

```css
/* Exemple de variables CSS utilisées */
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --text-primary: #1a1a1a;
  --text-secondary: #666666;
  --accent: /* couleur choisie par l'utilisateur */;
}

[data-theme="dark"] {
  --bg-primary: #1a1a1a;
  --bg-secondary: #2a2a2a;
  --text-primary: #ffffff;
  --text-secondary: #aaaaaa;
}
```

---

## Navigation

L'application utilise une **barre de navigation fixe en bas de l'écran**, conforme aux conventions des applications mobiles modernes :

| Icône | Section |
|---|---|
| 🏠 | Accueil |
| 🍎 | Nutrition |
| 🏆 | Sport |
| 📊 | Stats |
| 👤 | Profil |
| ⚙️ | Paramètres |

Ce choix de navigation respecte les **guidelines UX mobiles** et facilite l'utilisation en mode PWA installée.

---

## Retour

← [[Home]]