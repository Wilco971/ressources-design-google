# Ressources design Google — post de @lwssfxhj

Source : post X de @lwssfxhj (11 décembre 2026), partagé par Wilco le 2026-12-12.
**Demande de Wilco (2026-12-12) : enregistrer ces 11 ressources et les appliquer aux prochains projets.**
Dépôts GitHub copiés localement dans `~/workspace/design-references/google-design/` le 2026-12-12 (demolab, design.md, stitch-skills, modern-web-guidance, chrome-devtools-mcp).

## Les 11 ressources

1. **gemini-frontend-design** — dépôt `google-gemini/demolab` (local : `google-design/demolab/`)
   Skills, prompts et scripts des démos Gemini : design frontend qui évite le look « IA générique ».
2. **DESIGN.md** — dépôt `google-labs-code/design.md` (local : `google-design/design.md/`)
   Format de fiche de marque : couleurs, polices, layouts, espacements — pour qu'une IA applique toujours la même identité visuelle.
3. **Atmospheric Glass** — exemple dans le dépôt design.md (`examples/atmospheric-glass/DESIGN.md`)
   Modèle d'effet verre dépoli haut de gamme prêt à appliquer.
4. **extract-design-md** — dépôt `google-labs-code/stitch-skills` (local : `google-design/stitch-skills/`)
   Extrait couleurs, polices et mise en page d'un site existant et génère son DESIGN.md.
5. **enhance-prompt** — même dépôt stitch-skills
   Transforme une demande vague en instructions de design détaillées et professionnelles.
6. **modern-web-guidance** — dépôt `GoogleChrome/modern-web-guidance` (local : `google-design/modern-web-guidance/`)
   Guide des APIs web modernes : animations au défilement, transitions de pages, interactions avancées en CSS/JS moderne.
7. **a11y-debugging** — dépôt `ChromeDevTools/chrome-devtools-mcp` (local : `google-design/chrome-devtools-mcp/`)
   Audit d'accessibilité : lisibilité, contrastes, taille des boutons, navigation clavier.
8. **Guide officiel de prompts Nano Banana** — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
   Techniques et modèles de prompts officiels Google pour la génération d'images.
9. **Guide officiel de prompts Veo 3.1** — https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
   Mouvements de caméra, cohérence des personnages, rendu cinéma et son pour la vidéo IA.
10. **Identité visuelle Google AI** — https://design.google/library/google-ai-era-visual-identity
    La méthode couleur et le langage visuel des équipes design de Google.
11. **Learn Responsive Design** — https://web.dev/learn/design
    Cours gratuit web.dev : adapter les pages à ordinateur, tablette et mobile.

## Comment les appliquer aux projets de Wilco

- **DESIGN.md (n°2) + extract-design-md (n°4)** : créer une fiche de marque par projet (GUMBOUM, Figélia, Skyvant, Planézia) — c'est la forme écrite de la règle de Wilco « copier le modèle fidèlement » : la fiche fixe couleurs, polices et espacements, et chaque page ou visuel produit ensuite la respecte. Pour un site modèle donné par Wilco, extract-design-md sert à en tirer la fiche avant de construire.
- **gemini-frontend-design (n°1)** : à consulter avant toute nouvelle page pour éviter les mises en page génériques.
- **modern-web-guidance (n°6)** : référence pour les pages immersives (défilement doux, scènes épinglées, transitions) — la suite logique de la page immersive GUMBOUM.
- **Guide Nano Banana (n°8)** : à relire avant chaque session de génération de visuels produit (GUMBOUM et suivants) pour monter en qualité.
- **Guide Veo 3.1 (n°9)** : référence pour les futures vidéos produits et les vidéos Figélia.
- **a11y-debugging (n°7)** : contrôle qualité avant livraison d'une page (contrastes, boutons, lisibilité mobile).
- **Atmospheric Glass (n°3), identité Google AI (n°10), responsive design (n°11)** : références de style et de méthode, à consulter selon le besoin du projet.
