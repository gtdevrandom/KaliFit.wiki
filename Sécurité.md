<html><body>
<!--StartFragment--><html><head></head><body><h1>🔒 Sécurité</h1>
<p>La sécurité est un aspect central de KaliFit, notamment en ce qui concerne la protection des clés API et la confidentialité des données utilisateur.</p>
<hr>
<h2>Principe fondamental</h2>
<blockquote>
<p><strong>Aucune clé API sensible n'est jamais exposée côté client (navigateur).</strong></p>
</blockquote>
<hr>
<h2>Architecture proxy Vercel</h2>
<p>La clé API Hugging Face est stockée dans les <strong>variables d'environnement Vercel</strong> et n'est accessible que par les fonctions serverless côté serveur.</p>
<h3>Flux de la requête IA</h3>
<pre><code>┌─────────────────────────┐
│   Navigateur (client)   │
│                         │
│  script.js construit    │
│  un prompt contextualisé│
│  (profil + données jour)│
└───────────┬─────────────┘
            │
            │ POST /api/... (HTTPS, sans clé API)
            │
            ▼
┌─────────────────────────┐
│  Vercel Serverless Fn   │
│         api/            │
│                         │
│  Lit HUGGINGFACE_API_KEY│
│  depuis l'environnement │
│  Vercel (jamais exposée)│
└───────────┬─────────────┘
            │
            │ POST vers Hugging Face
            │ Authorization: Bearer &lt;clé secrète&gt;
            │
            ▼
┌─────────────────────────┐
│  Hugging Face           │
│  Inference API          │
└───────────┬─────────────┘
            │
            │ Réponse JSON (suggestion IA)
            │
            ▼
┌─────────────────────────┐
│  Vercel Serverless Fn   │
│                         │
│  Extrait la réponse     │
│  et la renvoie au client│
└───────────┬─────────────┘
            │
            │ Réponse traitée (texte uniquement)
            │
            ▼
┌─────────────────────────┐
│   Navigateur (client)   │
│                         │
│  Affichage de la        │
│  suggestion IA          │
└─────────────────────────┘
</code></pre>
<hr>
<h2>Données utilisateur</h2>
<h3>Stockage local uniquement</h3>
<p>Toutes les données personnelles (profil, poids, séances sportives, alimentation, sommeil) sont stockées <strong>exclusivement dans le <code>localStorage</code> du navigateur</strong>.</p>

Donnée | Stockage | Transmission serveur
-- | -- | --
Profil (nom, taille, âge) | localStorage | ❌ Jamais
Historique poids | localStorage | ❌ Jamais
Séances sportives | localStorage | ❌ Jamais
Journal alimentaire | localStorage | ❌ Jamais
Historique sommeil | localStorage | ❌ Jamais
Préférences UI | localStorage | ❌ Jamais


<h3>Requêtes OpenFoodFacts</h3>
<p>Les recherches d'aliments sont envoyées à l'API publique OpenFoodFacts. Ces requêtes :</p>
<ul>
<li>Ne contiennent <strong>aucune donnée personnelle</strong></li>
<li>Sont des requêtes publiques de type moteur de recherche</li>
<li>Ne nécessitent aucune authentification</li>
</ul>
<h3>Requêtes IA (Hugging Face via proxy)</h3>
<p>Les prompts envoyés à l'IA via le proxy Vercel peuvent contenir des données agrégées (ex. : calories totales du jour, type d'objectif). Ces données :</p>
<ul>
<li>Sont <strong>anonymes</strong> (aucun identifiant personnel)</li>
<li>Ne sont <strong>pas stockées</strong> par la serverless function</li>
<li>Sont utilisées uniquement pour générer la suggestion</li>
</ul>
<hr>
<h2>Bonne pratique : variable d'environnement</h2>
<pre><code class="language-bash"># ✅ Correct : clé dans les variables d'environnement Vercel
HUGGINGFACE_API_KEY=hf_xxxxxxxxxxxxxxxxxxxxxxxx

# ❌ À ne jamais faire : clé en dur dans le code
const API_KEY = "hf_xxxxxxxxxxxxxxxxxxxxxxxx"; // DANGER
</code></pre>
<hr>
<h2>Réinitialisation des données</h2>
<p>L'utilisateur peut à tout moment supprimer l'intégralité de ses données locales via <strong>Paramètres → Vider le cache</strong>. Cette action efface toutes les entrées du <code>localStorage</code> liées à KaliFit.</p>
<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html>