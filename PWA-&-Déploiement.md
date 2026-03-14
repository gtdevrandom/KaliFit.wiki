<html><body>
<!--StartFragment--><html><head></head><body><h1>📱 PWA &amp; Déploiement</h1>
<hr>
<h2>Qu'est-ce qu'une PWA ?</h2>
<p>Une <strong>Progressive Web App (PWA)</strong> est une application web qui offre une expérience proche d'une application native. Elle peut être installée sur l'écran d'accueil d'un smartphone ou sur le bureau d'un ordinateur, et peut fonctionner hors-ligne.</p>
<p>KaliFit implémente les deux piliers d'une PWA :</p>
<ol>
<li><strong>Web App Manifest</strong> — décrit l'application (nom, icônes, thème)</li>
<li><strong>Service Worker</strong> — gère le cache et le fonctionnement hors-ligne</li>
</ol>
<hr>
<h2>Web App Manifest (<code>manifest.json</code>)</h2>
<p>Le fichier <code>manifest.json</code> déclare KaliFit comme une PWA installable.</p>
<h3>Propriétés clés</h3>

Propriété | Valeur
-- | --
name | KaliFit
short_name | KaliFit
display | standalone (sans barre d'adresse)
start_url | /
theme_color | Couleur principale de l'app
background_color | Couleur de l'écran de démarrage
icons | logo-192.png (192×192) + logo-512.png (512×512)


<p>Le mode <code>standalone</code> permet à l'application de s'afficher sans l'interface du navigateur, comme une app native.</p>
<hr>
<h2>Service Worker (<code>sw.js</code>)</h2>
<p>Le Service Worker est un script JavaScript qui s'exécute en arrière-plan, indépendamment de la page web. Il intercepte les requêtes réseau et peut servir des ressources depuis le cache.</p>
<h3>Stratégie de cache</h3>
<p>KaliFit utilise une stratégie <strong>cache-first</strong> pour les ressources statiques :</p>
<pre><code>Navigateur fait une requête
        │
        ▼
Service Worker intercepte
        │
        ├─ Ressource en cache ? ──→ OUI → Retourne depuis le cache ⚡
        │
        └─ NON → Requête réseau → Met en cache → Retourne la réponse
</code></pre>
<h3>Ressources mises en cache</h3>
<ul>
<li><code>index.html</code></li>
<li><code>style.css</code></li>
<li><code>script.js</code></li>
<li><code>ai-config.js</code></li>
<li><code>manifest.json</code></li>
<li>Icônes (<code>images/</code>)</li>
</ul>
<h3>Fonctionnement hors-ligne</h3>
<p>Grâce au Service Worker, KaliFit fonctionne <strong>sans connexion internet</strong> pour toutes les fonctionnalités locales :</p>
<ul>
<li>Consultation du dashboard</li>
<li>Journal alimentaire (données déjà saisies)</li>
<li>Historique des séances</li>
<li>Statistiques et graphiques</li>
<li>Paramètres et préférences</li>
</ul>
<blockquote>
<p>Les fonctionnalités nécessitant le réseau (recherche OpenFoodFacts, suggestions IA) ne sont pas disponibles hors-ligne.</p>
</blockquote>
<hr>
<h2>Installation de l'application</h2>
<h3>Sur mobile (Android — Chrome)</h3>
<ol>
<li>Ouvrir <a href="https://kali-fit.vercel.app">kali-fit.vercel.app</a> dans Chrome</li>
<li>Appuyer sur le menu ⋮ (trois points)</li>
<li>Sélectionner <strong>"Ajouter à l'écran d'accueil"</strong></li>
<li>Confirmer l'installation</li>
</ol>
<h3>Sur mobile (iOS — Safari)</h3>
<ol>
<li>Ouvrir <a href="https://kali-fit.vercel.app">kali-fit.vercel.app</a> dans Safari</li>
<li>Appuyer sur le bouton <strong>Partager</strong> (icône carré avec flèche)</li>
<li>Sélectionner <strong>"Sur l'écran d'accueil"</strong></li>
<li>Confirmer</li>
</ol>
<h3>Sur desktop (Chrome / Edge)</h3>
<ol>
<li>Ouvrir <a href="https://kali-fit.vercel.app">kali-fit.vercel.app</a></li>
<li>Cliquer sur l'icône d'installation dans la barre d'adresse (⊕)</li>
<li>Confirmer l'installation</li>
</ol>
<p>L'application s'ouvre alors dans sa propre fenêtre, sans interface navigateur.</p>
<hr>
<h2>Déploiement sur Vercel</h2>
<p>Vercel est la plateforme d'hébergement choisie pour KaliFit. Elle offre :</p>
<ul>
<li><strong>Déploiement continu</strong> depuis GitHub (chaque push sur <code>main</code> déclenche un nouveau déploiement)</li>
<li><strong>Serverless Functions</strong> pour le proxy IA sécurisé (dossier <code>api/</code>)</li>
<li><strong>CDN mondial</strong> pour des temps de chargement rapides</li>
<li><strong>HTTPS automatique</strong> (requis pour les PWA et les Service Workers)</li>
<li><strong>Tier gratuit</strong> suffisant pour un projet de cette envergure</li>
</ul>
<h3>Pipeline de déploiement</h3>
<pre><code>Push sur la branche main
        │
        ▼
GitHub déclenche un webhook Vercel
        │
        ▼
Vercel build (statique, pas de build step nécessaire)
        │
        ▼
Déploiement sur le CDN Vercel
        │
        ▼
URL de production mise à jour : kali-fit.vercel.app
</code></pre>
<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html># 📱 PWA & Déploiement

---

## Qu'est-ce qu'une PWA ?

Une **Progressive Web App (PWA)** est une application web qui offre une expérience proche d'une application native. Elle peut être installée sur l'écran d'accueil d'un smartphone ou sur le bureau d'un ordinateur, et peut fonctionner hors-ligne.

KaliFit implémente les deux piliers d'une PWA :
1. **Web App Manifest** — décrit l'application (nom, icônes, thème)
2. **Service Worker** — gère le cache et le fonctionnement hors-ligne

---

## Web App Manifest (`manifest.json`)

Le fichier `manifest.json` déclare KaliFit comme une PWA installable.

### Propriétés clés

| Propriété | Valeur |
|---|---|
| `name` | KaliFit |
| `short_name` | KaliFit |
| `display` | `standalone` (sans barre d'adresse) |
| `start_url` | `/` |
| `theme_color` | Couleur principale de l'app |
| `background_color` | Couleur de l'écran de démarrage |
| `icons` | logo-192.png (192×192) + logo-512.png (512×512) |

Le mode `standalone` permet à l'application de s'afficher sans l'interface du navigateur, comme une app native.

---

## Service Worker (`sw.js`)

Le Service Worker est un script JavaScript qui s'exécute en arrière-plan, indépendamment de la page web. Il intercepte les requêtes réseau et peut servir des ressources depuis le cache.

### Stratégie de cache

KaliFit utilise une stratégie **cache-first** pour les ressources statiques :

```
Navigateur fait une requête
        │
        ▼
Service Worker intercepte
        │
        ├─ Ressource en cache ? ──→ OUI → Retourne depuis le cache ⚡
        │
        └─ NON → Requête réseau → Met en cache → Retourne la réponse
```

### Ressources mises en cache

- `index.html`
- `style.css`
- `script.js`
- `ai-config.js`
- `manifest.json`
- Icônes (`images/`)

### Fonctionnement hors-ligne

Grâce au Service Worker, KaliFit fonctionne **sans connexion internet** pour toutes les fonctionnalités locales :
- Consultation du dashboard
- Journal alimentaire (données déjà saisies)
- Historique des séances
- Statistiques et graphiques
- Paramètres et préférences

> Les fonctionnalités nécessitant le réseau (recherche OpenFoodFacts, suggestions IA) ne sont pas disponibles hors-ligne.

---

## Installation de l'application

### Sur mobile (Android — Chrome)

1. Ouvrir [[kali-fit.vercel.app](https://kali-fit.vercel.app/)](https://kali-fit.vercel.app) dans Chrome
2. Appuyer sur le menu ⋮ (trois points)
3. Sélectionner **"Ajouter à l'écran d'accueil"**
4. Confirmer l'installation

### Sur mobile (iOS — Safari)

1. Ouvrir [[kali-fit.vercel.app](https://kali-fit.vercel.app/)](https://kali-fit.vercel.app) dans Safari
2. Appuyer sur le bouton **Partager** (icône carré avec flèche)
3. Sélectionner **"Sur l'écran d'accueil"**
4. Confirmer

### Sur desktop (Chrome / Edge)

1. Ouvrir [[kali-fit.vercel.app](https://kali-fit.vercel.app/)](https://kali-fit.vercel.app)
2. Cliquer sur l'icône d'installation dans la barre d'adresse (⊕)
3. Confirmer l'installation

L'application s'ouvre alors dans sa propre fenêtre, sans interface navigateur.

---

## Déploiement sur Vercel

Vercel est la plateforme d'hébergement choisie pour KaliFit. Elle offre :

- **Déploiement continu** depuis GitHub (chaque push sur `main` déclenche un nouveau déploiement)
- **Serverless Functions** pour le proxy IA sécurisé (dossier `api/`)
- **CDN mondial** pour des temps de chargement rapides
- **HTTPS automatique** (requis pour les PWA et les Service Workers)
- **Tier gratuit** suffisant pour un projet de cette envergure

### Pipeline de déploiement

```
Push sur la branche main
        │
        ▼
GitHub déclenche un webhook Vercel
        │
        ▼
Vercel build (statique, pas de build step nécessaire)
        │
        ▼
Déploiement sur le CDN Vercel
        │
        ▼
URL de production mise à jour : kali-fit.vercel.app
```

---

## Retour

← [[Home]]