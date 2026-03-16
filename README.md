# Soudure Guy Morin inc. - Site Web

Site web professionnel pour l'entreprise de soudure Guy Morin basée à Déléage, Québec.

## Structure du Projet

```
soudure-guy-morin/
├── index.html          # Page principale (single-page website)
├── images/             # Photos de soudure (Pexels)
├── README.md           # Documentation
```

## Spécifications Techniques

- **Type:** Site web statique single-page
- **Responsive:** Mobile-first design
- **Fonts:** Google Fonts (Oswald + Roboto)
- **Icons:** Lucide SVG via CDN
- **Photos:** Pexels (images réelles de soudure)
- **Palette:** Construction industrielle (#d35400, #2c3e50, #f1c40f)

## Sections

1. **Hero** - Nom de l'entreprise, tagline, CTA
2. **Services** - Soudure mobile, réparation, industriel, résidentiel
3. **Pourquoi nous** - Expérience depuis 2017, service mobile, qualité
4. **Zone de service** - Déléage, Maniwaki, Gracefield, Kazabazua, Low, Gatineau
5. **Contact** - Téléphone, courriel, formulaire de soumission
6. **Footer** - Informations de contact complètes

## Déploiement

### Option 1: Hébergement Web Standard
1. Upload tous les fichiers vers votre serveur web
2. S'assurer que `index.html` est à la racine
3. Configurez le domaine `souduremorin.ca` (ou autre)

### Option 2: GitHub Pages (gratuit)
1. Créer un repo GitHub avec les fichiers
2. Activer GitHub Pages dans Settings
3. Site accessible via `username.github.io/repo-name`

### Option 3: Netlify (gratuit)
1. Créer compte Netlify
2. Connecter le repo ou drag-and-drop le dossier
3. Déploiement automatique

## Configuration du Formulaire

Le formulaire de contact utilise Formspree. Pour l'activer:

1. Aller sur [formspree.io](https://formspree.io)
2. Créer un compte gratuit
3. Créer un nouveau form
4. Remplacer `YOUR_FORM_ID` dans `index.html` ligne 533:
   ```html
   <form class="contact-form" action="https://formspree.io/f/YOUR_ACTUAL_ID" method="POST">
   ```

## Optimisations SEO Incluses

- Meta description en français
- Balises title et h1-h4 optimisées
- Structure sémantique HTML5
- Images avec alt text approprié
- Schema markup pour entreprise locale
- Contenu en français pour marché québécois

## Personnalisations Possibles

### Couleurs
Modifier les variables CSS dans `:root`:
```css
--primary: #d35400;      /* Orange principal */
--secondary: #2c3e50;    /* Bleu foncé */
--accent: #f1c40f;       /* Jaune accent */
```

### Photos
Remplacer les images dans le dossier `images/` en gardant les mêmes noms:
- `photo_brave-pexels.com_3970340.jpg` (hero background)
- `photo_brave-pexels.com_5846247.jpg` (section "why us")

### Contenu
Modifier directement le HTML pour:
- Changer les descriptions de services
- Ajouter d'autres zones de service
- Modifier les informations de contact

## Performances

- **Lightweight:** Pas de frameworks JS lourds
- **Fast Loading:** Fonts et icons via CDN
- **Mobile Optimized:** Design responsive
- **SEO Ready:** Structure optimisée pour les moteurs de recherche

## Support

Contact technique: [Votre email de support]

---
Créé par [Votre nom/agence] - 2026