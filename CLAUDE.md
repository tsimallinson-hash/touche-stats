# Touche — Suivi de mes lancers en touche (rugby)

## Objectif

Application web extrêmement simple, mobile-first, pour enregistrer mes lancers en touche
pendant mes entraînements et suivre l'évolution de mon taux de réussite dans le temps.

Usage : un seul utilisateur (moi), sur mon téléphone, pendant l'entraînement.
Pas de compte, pas de backend, pas de connexion réseau nécessaire pour l'utiliser
(PWA installable, fonctionne offline).

## Principes directeurs (hérités de Librarium)

- **Un seul fichier HTML autoporté** (`index.html`) : HTML + CSS + JS inline, pas de
  build step, pas de framework. Simplicité de maintenance avant tout.
- **PWA installable** : `manifest.json` + `sw.js` (service worker) pour un usage
  offline sur iPhone, comme Librarium.
- **Déploiement GitHub Pages**, exactement comme Librarium :
  - Repo GitHub dédié (ex. `touche-stats`)
  - Repo local sous WSL (`/mnt/c/users/amallinson/touche-stats`)
  - Chaîne : édition → vérif locale → bump cache `sw.js` → commit → push → dispo sur
    l'iPhone en PWA
- **Pas de fichier data externe en JSON statique** (contrairement à Librarium) : ici
  les données sont écrites par l'utilisateur en temps réel, donc stockage en
  `localStorage` du navigateur. Pas de sync multi-appareil dans la v1 (non demandé).

## Modèle de données

```json
// Clé localStorage : "touche_sessions"
[
  {
    "id": "uuid-ou-timestamp",
    "date": "2026-07-20T18:32:00.000Z",
    "weather": "bonne", // "bonne" | "venteuse" | "pluvieuse"
    "throws": [
      { "distance": 10, "success": true },
      { "distance": 10, "success": false },
      { "distance": 5, "success": true }
    ]
  }
]
```

Distances possibles : `5, 8, 10, 12, 15` (mètres), fixes, boutons pré-définis
(pas de saisie libre).

Stats consolidées par séance = calculées à la volée à partir de `throws`
(pas besoin de les stocker en dur) :
- Nombre de lancers, nombre de réussites, % de réussite global
- % de réussite par distance

## Flux utilisateur

### 1. Nouvelle séance

- Bouton "Nouvelle séance" sur l'écran d'accueil.
- Boucle répétée pendant toute la séance, écran unique et rapide (usage pendant
  l'entraînement, donc peu de taps) :
  1. Choix de la distance : 5 gros boutons `5m / 8m / 10m / 12m / 15m`
  2. Choix du résultat : 2 gros boutons `Réussi ✅ / Raté ❌`
  3. Retour immédiat à l'étape 1 pour le lancer suivant (pas d'écran de
     confirmation intermédiaire — vitesse avant tout)
  4. Un compteur discret affiche le nombre de lancers déjà faits dans la
     séance en cours + le % de réussite en direct.
- Bouton "Terminer la séance" toujours visible.

### 2. Fin de séance

- Au clic sur "Terminer la séance" :
  1. Demander la météo : 3 boutons `Bonne ☀️ / Venteuse 💨 / Pluvieuse 🌧️`
  2. Enregistrer la séance (date = maintenant, throws de la séance, weather choisie)
     dans `localStorage`.
  3. Afficher un récap de la séance qui vient d'être faite (nombre de lancers,
     % réussite global, % réussite par distance).
  4. Retour à l'écran d'accueil.

### 3. Suivi des statistiques (écran "Historique")

- Liste des séances passées (date, météo, % réussite, nb lancers), triée
  du plus récent au plus ancien.
- Filtre par distance (5/8/10/12/15m ou "toutes") qui recalcule :
  - Un graphique simple d'évolution du % de réussite dans le temps
    (une séance = un point, filtré sur la distance choisie si sélectionnée)
  - Le % de réussite global sur la période filtrée
- Clic sur une séance de la liste → détail de la séance (tous les lancers,
  distance par distance).

## Écrans (3 au total)

1. **Accueil** : bouton "Nouvelle séance" + bouton "Historique" + résumé rapide
   (dernière séance, tendance globale)
2. **Séance en cours** : boucle distance → résultat, décrite ci-dessus
3. **Historique** : liste + filtre + graphique

## Contraintes techniques

- Mobile-first, gros boutons (utilisation sur le terrain, potentiellement à
  une main, parfois avec les mains humides/sales)
- Pas de dépendance externe lourde ; un petit lib de graph en vanilla JS/canvas
  suffit (pas besoin de Chart.js pour un simple graphique de tendance — mais
  libre choix de l'implémentation la plus simple à maintenir)
- Couleurs/thème libres, mais rester cohérent et sobre (pas besoin du thème
  gothique de Librarium ici — thème "terrain de rugby" sobre : verts/blancs)
- Aucune donnée sensible, pas de besoin de chiffrement

## Structure de projet attendue

```
touche-stats/
├── index.html      # app complète (HTML+CSS+JS)
├── manifest.json   # PWA manifest
├── sw.js           # service worker (cache offline)
├── icons/          # icônes PWA (à générer)
└── CLAUDE.md        # ce fichier
```

## Déploiement (identique à Librarium)

1. Créer le repo GitHub `touche-stats`
2. Cloner sous WSL dans `/mnt/c/users/amallinson/touche-stats`
3. Activer GitHub Pages sur la branche principale
4. Même chaîne de validation que Librarium : édition → vérif locale dans le
   navigateur → bump du nom de cache dans `sw.js` (pour forcer le refresh PWA) →
   commit → push → app à jour sur l'iPhone en PWA
