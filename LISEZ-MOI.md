# Tibb Nabawi : mise en ligne dans le Pi Browser

Contenu : index.html (l'app, SDK Pi inclus) et validation-key.txt (à remplacer).

## 1. Héberger (gratuit, HTTPS obligatoire)
Netlify Drop (app.netlify.com/drop) : glissez le dossier, vous obtenez une URL https://xxx.netlify.app.
Alternatives : GitHub Pages, Vercel, Cloudflare Pages.

## 2. Enregistrer l'app dans le Pi Developer Portal
1. Dans le Pi Browser, ouvrez develop.pi et créez une nouvelle app (nom, description, réseau Testnet pour commencer).
2. Renseignez l'URL de l'app (celle de l'étape 1).
3. Le portail vous donne une clé de validation de domaine : mettez-la comme seul contenu de validation-key.txt, puis redéployez. Le fichier doit être lisible sur https://VOTRE-URL/validation-key.txt.
4. Lancez la vérification du domaine dans le portail.

## 3. Tester
Dans le Pi Browser, ouvrez l'URL de test fournie par le portail (ou le Sandbox), puis touchez « π Connexion » : votre pseudo Pi doit s'afficher.
Dans index.html, SANDBOX = true pour les tests. Passez à false pour la production.

## 4. Mainnet
Après les tests, suivez les étapes de validation du portail pour le réseau principal.
Les procédures de Pi évoluent : vérifiez la documentation officielle (pi-apps.github.io/community-developer-guide).

## Paiements en Pi (optionnel)
Il faut un petit serveur pour approuver et compléter les paiements avec votre clé API. Demandez-moi et je le prépare.
