[README_Version3.md](https://github.com/user-attachments/files/21678262/README_Version3.md)
# Site vitrine statique — GAEDH

## Structure
- `index.html`
- `styles.css`
- `script.js`
- `images/logo-gaedh.png` (logo à placer ici)

## Remplacements à faire
- Dans `index.html` : remplacez `https://formspree.io/f/yourFormID` par votre endpoint Formspree ou votre URL de traitement (voir ci-dessous).
- Les adresses de contact affichées sont :  
  - **Email** : `jgaedh@gmail.com` et `jgaedhcoodination@gmail.com`
  - **WhatsApp** : `+50941552298`, `+50938462721`, `+50943115845`

## Déploiement rapide

### Option A — GitHub Pages (gratuit)
1. Créez un dépôt GitHub nommé `gaedh-site`.
2. Uploadez tous les fichiers dans la branche `main`, y compris le dossier `images/` et le logo nommé `logo-gaedh.png`.
3. Dans les paramètres du dépôt, activez **Pages** et sélectionnez la branche `main` et le dossier `/ (root)`.
4. Le site sera accessible à `https://<votre-nom-utilisateur>.github.io/gaedh-site/`.

### Option B — Netlify (facile + continu)
1. Créez un compte sur Netlify.
2. Connectez votre dépôt GitHub et sélectionnez le projet.
3. Netlify déploie automatiquement et vous donne une URL, que vous pouvez remplacer par votre domaine.

### Option C — Vercel
- Même principe que Netlify : connectez le dépôt et déployez.

## Hébergement avec un domaine personnalisé
- Achetez un domaine (ex: OVH, Namecheap).
- Dans Netlify/GitHub Pages/Vercel, suivez la documentation pour ajouter votre domaine et créer les enregistrements DNS (A / CNAME).

## Remarques
- Ce site est statique. Pour fonctionnalités avancées (espace membre, base de données), il faudra ajouter un backend (Node/Express, Firebase, Supabase, etc.).

---

## À faire par vous-même

1. **Ajoutez le logo :**
   - Placez l’image (fichier fourni, ex : `logo-gaedh.png`) dans le dossier `images/`.

2. **Créez un endpoint Formspree pour le formulaire de contact :**
   - Rendez-vous sur [formspree.io](https://formspree.io/), créez un compte avec l’un de vos e-mails, créez un nouveau formulaire et récupérez l’URL du type `https://formspree.io/f/xxxxxx`.
   - Remplacez cette URL dans l’attribut `action` du formulaire dans `index.html`.

3. **Publiez le site sur GitHub Pages ou Netlify :**
   - Suivez les étapes ci-dessus selon la plateforme choisie.

---

*(Remplacez impérativement l'endpoint Formspree par votre URL Formspree réelle pour la réception des messages du formulaire.)*
