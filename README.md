# ahmed-mek.github.io

Portfolio site of Ahmed Ahmed, served by GitHub Pages from the `portfolio` branch.
Languages: English, Turkish, Arabic and Spanish (`assets/lang/*.json`, applied by `assets/js/i18n.js`).

Content is generated from an evidence-checked profile kept in a separate private repository
(`scripts/career.py site`): the language files, the text blocks of `index.html`, `projects-md/`,
`assets/images/projects/`, `assets/js/certificates-data.js` and the CV PDFs in `assets/cv/`.
Edit the profile there and re-run the sync instead of editing those files here.

Layout, styles and scripts are hand-maintained. Based on the vCard personal portfolio template (MIT, see LICENSE).

Local preview: `python3 -m http.server` in this folder, then open http://localhost:8000.
