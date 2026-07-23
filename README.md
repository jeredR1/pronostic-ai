# Pronostic.IA

Analyses gratuites de matchs de foot générées par IA, 4h avant chaque coup d'envoi.
5 grands championnats (Premier League, La Liga, Bundesliga, Serie A, Ligue 1) + Ligue des Champions.

## Comment ça marche

1. Un cron GitHub Actions tourne toutes les heures (gratuit).
2. Il regarde s'il y a des matchs qui démarrent dans ~4h.
3. Pour chaque match trouvé : récupère la forme des équipes, le classement et les
   confrontations directes via football-data.org, puis envoie tout à Gemini qui génère
   une analyse complète en JSON.
4. Le résultat est sauvegardé dans `public/data/` et commit automatiquement.
5. Netlify redéploie le site à chaque commit (site 100% statique, pas de serveur).
6. Tous les visiteurs voient la même page déjà générée — aucun coût par visiteur.

## Mise en route (à faire une seule fois)

### 1. Récupérer les clés API
- football-data.org : inscription sur https://www.football-data.org/client/register
- Gemini : clé sur https://aistudio.google.com (bouton "Get API key")

### 2. Tester en local
```bash
cp .env.example .env
# remplis .env avec tes deux clés
npm run generate
```
Ça va chercher les matchs des 3 prochains jours et générer les analyses pour ceux qui
démarrent dans la fenêtre des 4h. Comme il n'y en aura pas forcément au moment du test,
tu peux baisser temporairement `hoursBeforeKickoff` dans `scripts/config.js` à une grande
valeur (ex: 72) pour forcer la génération et vérifier que tout fonctionne, puis remettre 4.

### 3. Créer le dépôt GitHub
```bash
git init
git add .
git commit -m "Premier commit"
# crée un repo vide sur github.com puis :
git remote add origin https://github.com/TON_USER/pronostic-ia.git
git branch -M main
git push -u origin main
```

### 4. Ajouter les clés comme secrets GitHub
Sur GitHub : Settings → Secrets and variables → Actions → New repository secret
- `FOOTBALL_DATA_API_KEY`
- `GEMINI_API_KEY`

Le workflow `.github/workflows/generate-analyses.yml` tournera automatiquement toutes les
heures dès que c'est fait. Tu peux aussi le lancer manuellement depuis l'onglet "Actions"
du repo (bouton "Run workflow").

### 5. Connecter Netlify
- Nouveau site depuis Git → sélectionne le repo
- Dossier de publication : `public`
- Pas de commande de build nécessaire (site statique)

### 6. Adsterra
Une fois le site en ligne avec du contenu, inscris ton site sur Adsterra et remplace les
`<div class="ad-slot">` dans `public/index.html` et `public/match.html` par les codes
publicitaires fournis.

## Prochaines étapes possibles
- Ajouter Europa League + Conference League via API-Football (100 req/jour gratuits,
  suffisant si on ne l'utilise que pour ces 2 compétitions)
- Page dédiée par championnat
- Historique des pronostics passés vs résultats réels (crédibilité du site)
