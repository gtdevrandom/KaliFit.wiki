<html><body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Architecture technique</h1>
<hr>
<h2>Structure des fichiers</h2>
<pre><code>KaliFit/
├── index.html          # Application monopage (SPA) — toutes les vues
├── style.css           # Feuille de styles globale + thèmes clair/sombre
├── script.js           # Logique front-end : navigation, données, UI
├── ai-config.js        # Configuration des appels au modèle IA
├── manifest.json       # Manifeste PWA (nom, icônes, thème, mode standalone)
├── sw.js               # Service Worker (cache hors-ligne)
├── api/                # Fonctions serverless Vercel (proxy sécurisé)
├── images/
│   ├── logo-192.png    # Icône PWA 192×192 px
│   └── logo-512.png    # Icône PWA 512×512 px
├── maquette_figma/
│   ├── app.png         # Capture de la maquette principale
│   └── pop_up.png      # Capture des modales
├── LICENSE
└── README.md
</code></pre>
<hr>
<h2>Rôle de chaque fichier</h2>

Fichier | Description
-- | --
index.html | Contient toutes les sections de l'app (dashboard, nutrition, sport, stats, profil, paramètres) rendues comme une SPA via JavaScript
style.css | Styles globaux, variables CSS pour les thèmes, responsive design
script.js | Navigation entre sections, gestion du localStorage, appels API nutritionnelles, calculs (IMC, BMR, TDEE, score de récupération…)
ai-config.js | Paramètres des requêtes IA : modèle utilisé, prompts système, formatage des réponses
sw.js | Service Worker : mise en cache des ressources statiques, stratégie cache-first
manifest.json | Déclaration PWA : nom, icônes, couleur de fond, mode d'affichage standalone
api/ | Routes serverless Vercel faisant office de proxy sécurisé vers Hugging Face


<blockquote>
<p>Les données ne quittent jamais le navigateur de l'utilisateur (sauf pour les requêtes API anonymes vers OpenFoodFacts).</p>
</blockquote>
<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>