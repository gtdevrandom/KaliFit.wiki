<html><body>
<!--StartFragment--><html><head></head><body><h1>🚀 Guide d'installation</h1>
<p>Cette page explique comment installer et exécuter KaliFit, que ce soit en local ou via un déploiement sur Vercel.</p>
<hr>
<h2>Prérequis</h2>

Outil | Utilité
-- | --
Git | Cloner le dépôt
Node.js (optionnel) | Utiliser la CLI Vercel
Vercel CLI (optionnel) | Déployer depuis le terminal
Compte Vercel | Hébergement + serverless functions
Clé API Hugging Face | Fonctionnalités IA


<blockquote>
<p>🔒 Ne jamais committer cette clé dans le code source. Voir la page [[Sécurité]] pour plus de détails.</p>
</blockquote>
<hr>
<h2>5. Obtenir une clé API Hugging Face</h2>
<ol>
<li>Créer un compte sur <a href="https://huggingface.co">huggingface.co</a></li>
<li>Aller dans <strong>Settings → Access Tokens</strong></li>
<li>Créer un token de type <strong>Read</strong></li>
<li>Copier la clé et la coller dans les variables d'environnement Vercel</li>
</ol>
<hr>
<h2>6. Vérification du déploiement</h2>
<p>Une fois déployé, l'application est accessible à l'URL fournie par Vercel (ex. <code>https://kali-fit.vercel.app</code>).</p>
<p>Pour vérifier que le proxy IA fonctionne, ajouter un aliment et vérifier que la <strong>Suggestion IA</strong> s'affiche dans la section Nutrition.</p>
<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html># 🚀 Guide d'installation

Cette page explique comment installer et exécuter KaliFit, que ce soit en local ou via un déploiement sur Vercel.

---

## Prérequis

| Outil | Utilité |
|---|---|
| [[Git](https://git-scm.com/)](https://git-scm.com/) | Cloner le dépôt |
| [[Node.js](https://nodejs.org/)](https://nodejs.org/) *(optionnel)* | Utiliser la CLI Vercel |
| [[Vercel CLI](https://vercel.com/docs/cli)](https://vercel.com/docs/cli) *(optionnel)* | Déployer depuis le terminal |
| Compte [[Vercel](https://vercel.com/)](https://vercel.com) | Hébergement + serverless functions |
| Clé API [[Hugging Face](https://huggingface.co/settings/tokens)](https://huggingface.co/settings/tokens) | Fonctionnalités IA |

---

## 1. Cloner le dépôt

```bash
git clone https://github.com/gtdevrandom/KaliFit.git
cd KaliFit
```

---

## 2. Utilisation en local (sans IA)

Aucune installation n'est nécessaire. Il suffit d'ouvrir `index.html` dans un navigateur moderne :

```bash
# Avec l'extension Live Server de VS Code
# ou simplement en double-cliquant sur index.html
```

> ⚠️ En mode local, les **fonctionnalités IA** (suggestions Hugging Face) ne fonctionneront pas, car elles nécessitent le proxy Vercel. Toutes les autres fonctionnalités (nutrition, sport, stats, profil) restent pleinement opérationnelles.

---

## 3. Déploiement sur Vercel

### Via l'interface web Vercel (recommandé)

1. Forker le dépôt sur GitHub
2. Aller sur [[vercel.com/new](https://vercel.com/new)](https://vercel.com/new)
3. Importer le dépôt forké
4. Ajouter la variable d'environnement suivante :

| Nom de la variable | Valeur |
|---|---|
| `HUGGINGFACE_API_KEY` | Ta clé API Hugging Face |

5. Cliquer sur **Deploy**

### Via la CLI Vercel

```bash
# Installer la CLI Vercel
npm install -g vercel

# Se connecter à Vercel
vercel login

# Déployer
vercel deploy

# Ajouter la variable d'environnement
vercel env add HUGGINGFACE_API_KEY
```

---

## 4. Variables d'environnement

| Variable | Obligatoire | Description |
|---|---|---|
| `HUGGINGFACE_API_KEY` | ✅ Pour l'IA | Clé d'accès à l'API Hugging Face |

> 🔒 Ne jamais committer cette clé dans le code source. Voir la page [[Sécurité]] pour plus de détails.

---

## 5. Obtenir une clé API Hugging Face

1. Créer un compte sur [[huggingface.co](https://huggingface.co/)](https://huggingface.co)
2. Aller dans **Settings → Access Tokens**
3. Créer un token de type **Read**
4. Copier la clé et la coller dans les variables d'environnement Vercel

---

## 6. Vérification du déploiement

Une fois déployé, l'application est accessible à l'URL fournie par Vercel (ex. `https://kali-fit.vercel.app`).

Pour vérifier que le proxy IA fonctionne, ajouter un aliment et vérifier que la **Suggestion IA** s'affiche dans la section Nutrition.

---

## Retour

← [[Home]]