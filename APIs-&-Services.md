<html><body>
<!--StartFragment--><html><head></head><body><h1>🔌 APIs &amp; Services</h1>
<p>KaliFit s'appuie sur deux services externes pour ses fonctionnalités principales.</p>
<hr>
<h2>1. OpenFoodFacts</h2>
<h3>Présentation</h3>
<p><a href="https://world.openfoodfacts.org">OpenFoodFacts</a> est une base de données alimentaire mondiale, collaborative et open-source. Elle recense des millions de produits avec leurs compositions nutritionnelles complètes.</p>
<h3>Caractéristiques</h3>

Propriété | Valeur
-- | --
Type | API REST publique
Authentification | Aucune (accès libre)
Coût | Gratuit
Langue | Multilingue
Format de réponse | JSON


<hr>
<h2>Retour</h2>
<p>← [[Home]]</p></body></html><!--EndFragment-->
</body>
</html># 🔌 APIs & Services

KaliFit s'appuie sur deux services externes pour ses fonctionnalités principales.

---

## 1. OpenFoodFacts

### Présentation

[[OpenFoodFacts](https://world.openfoodfacts.org/)](https://world.openfoodfacts.org) est une base de données alimentaire mondiale, collaborative et open-source. Elle recense des millions de produits avec leurs compositions nutritionnelles complètes.

### Caractéristiques

| Propriété | Valeur |
|---|---|
| Type | API REST publique |
| Authentification | Aucune (accès libre) |
| Coût | Gratuit |
| Langue | Multilingue |
| Format de réponse | JSON |

### Endpoint utilisé

```
GET https://world.openfoodfacts.org/cgi/search.pl
  ?search_terms={query}
  &search_simple=1
  &action=process
  &json=1
  &fields=product_name,nutriments,image_url
```

### Données récupérées

Pour chaque aliment, KaliFit extrait :

| Champ | Description |
|---|---|
| `product_name` | Nom du produit |
| `nutriments.energy-kcal_100g` | Calories pour 100g |
| `nutriments.proteins_100g` | Protéines pour 100g |
| `nutriments.carbohydrates_100g` | Glucides pour 100g |
| `nutriments.fat_100g` | Lipides pour 100g |
| `image_url` | Photo du produit (si disponible) |

### Calcul des apports

Les valeurs sont recalculées proportionnellement à la quantité saisie par l'utilisateur :

```
valeur_effective = (valeur_pour_100g × quantité_saisie_en_g) / 100
```

### Avantages

- Aucune clé API nécessaire → pas de gestion de secret côté client
- Base de données massive (plusieurs millions de produits)
- Données en open data, librement réutilisables

---

## 2. [Hugging Face](https://huggingface.co/) Inference API

### Présentation

[Hugging Face](https://huggingface.co) est une plateforme hébergeant des milliers de modèles de machine learning open-source. KaliFit utilise son **Inference API** pour générer des conseils personnalisés via un modèle de langage.

### Caractéristiques

| Propriété | Valeur |
|---|---|
| Type | API REST |
| Authentification | Bearer Token (clé API) |
| Coût | Gratuit (tier gratuit disponible) |
| Format de réponse | JSON |
| Accès | Via proxy Vercel uniquement (jamais en direct depuis le client) |

### Modèle utilisé

Le modèle de langage est configuré dans `ai-config.js`. Il est invoqué avec un **prompt système** définissant le rôle de coach fitness/nutrition, et un **prompt utilisateur** contenant le contexte de l'utilisateur (profil, données du jour, objectifs).

### Cas d'usage dans KaliFit

| Section | Suggestion générée |
|---|---|
| Nutrition | Ajustements de macronutriments, conseils alimentaires |
| Sport | Recommandations de type d'entraînement selon l'objectif |
| Statistiques | Analyse de la progression globale |
| Accueil | Résumé personnalisé de la journée |

### Architecture d'appel

L'appel à Hugging Face ne se fait **jamais directement depuis le navigateur**. Il transite obligatoirement par une Vercel Serverless Function. Voir [[Sécurité]] pour le détail du flux.

---

## APIs évaluées et non retenues

Dans le cadre du projet NSI, plusieurs pistes d'APIs ont été explorées avant d'arrêter les choix finaux :

| API / Idée | Statut | Motif |
|---|---|---|
| OpenFoodFacts | ✅ Retenu | Gratuit, open, pertinent |
| Hugging Face | ✅ Retenu | IA accessible, open-source |
| Spotify / Deezer / YouTube | ⚠️ Potentiel | Restrictions de licence audio |
| YouTube / Twitch | ⚠️ Potentiel | Complexité d'intégration |
| API météo / qualité de l'air | ❌ Refusé | Hors sujet pour un app fitness |
| API de trading | ❌ Refusé | Complètement hors sujet |
| API de plaques d'immatriculation | ❌ Refusé | Hors sujet |
| APIs d'images génératives | ❌ Refusé | Hors sujet |
| APIs de cybersécurité | ❌ Refusé | Hors sujet |
| API générateur d'insultes | ❌ Refusé | Inutile |
| Recherche d'utilisateurs GitHub | ❌ Refusé | Inutile |
| Affichage aléatoire d'animaux | ❌ Refusé | Inutile |

---

## Retour

← [[Home]]