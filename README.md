[README.md](https://github.com/user-attachments/files/30626132/README.md)
# Portfolio — Ibrahima Sory Barry

Site personnel présentant mon profil d'analyste de données (Excel, Power BI, SQL,
Python, R) appliqué à la gestion financière, matérielle et logistique. Page unique
en HTML/CSS/JS vanilla, sans framework ni dépendance externe.

## Contenu du site

- **Hero** — positionnement, photo, statistiques clés, CV téléchargeable
- **À propos** — profil, points forts, langues parlées
- **Compétences** — Data & BI, Gestion financière/matérielle/logistique, Terrain & organisation
- **Projets** — 6 études de cas filtrables par domaine (Finance & Logistique, RH,
  Excel & Power BI, SQL/Python/R), chacune avec contexte, outils, étapes et résultat chiffré
- **Expérience** — parcours professionnel (frise chronologique)
- **Formation** — diplôme académique et formations professionnelles 2022–2025
- **Contact** — email, téléphone, LinkedIn, GitHub, profil UNV, Facebook

## Structure du dépôt

```
index.html                       Page unique du site
Portfolio_Ibrahima_Sory_Barry.pdf   CV téléchargeable depuis le site
assets/
  css/style.css                  Feuille de style (thème navy & or, sections chaudes/froides)
  js/script.js                   Menu mobile + filtre des études de cas
  img/
    profile/profile.jpg          Photo de profil (recadrée, redressée)
    projects/                    Visuels des projets (graphiques réels issus des analyses)
```

## Lancer le site en local

Aucune installation n'est nécessaire : ouvrir `index.html` directement dans un
navigateur. Pour tester le menu mobile et le filtre de projets avec un rendu
identique à la mise en ligne (nécessite un serveur pour que le JavaScript
s'exécute normalement selon certains navigateurs/outils) :

```bash
python -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Déploiement (GitHub Pages)

```bash
git init
git add .
git commit -m "Portfolio initial"
git remote add origin https://github.com/ibrahima-Sory-Barry/<nom-du-depot>.git
git push -u origin main
```

Puis activer GitHub Pages sur le dépôt : **Settings → Pages → Deploy from branch**
(branche `main`, dossier `/`).

## Contenu des études de cas

Les 6 projets présentés (CongoSantéPlus / Power BI, RH Analytics DataLendo / SQL,
AfriMarket / Python, Analyse des ventes 2025 / Excel & Streamlit, Nettoyage CRM /
Excel, Analyse Santé Cameroun / R & Shiny) sont des projets réels, dont les fichiers
sources (classeurs, scripts, notebooks, dashboards) sont disponibles sur demande.

## Stack technique

HTML5, CSS3 (variables CSS, grid/flexbox, sans préprocesseur), JavaScript vanilla
(menu mobile, filtre de projets) — aucune dépendance, aucun build nécessaire.

## Contact

- Email : ibrahimasorybarry458@gmail.com
- Téléphone : +224 621 132 582
- LinkedIn : [linkedin.com/in/ibrahima-sory-barry](https://www.linkedin.com/in/ibrahima-sory-barry)
- GitHub : [@ibrahima-Sory-Barry](https://github.com/ibrahima-Sory-Barry)
