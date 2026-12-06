# PLAN - Zéro arrondi + design compact

Suite de `PLAN-neutral-shadcn-theme.md` (déjà livré, branche `theme/neutral-shadcn`). On garde
la palette zinc telle quelle. Deux changements de forme seulement.

## Objectif 1 - Aucun arrondi

- Tout `border-radius` de `page.html` passe à `0` : boutons, inputs, textarea, cartes, options,
  chips, pills, tags, bulles de discussion, menus / popovers, tooltips, badges, et aussi les
  éléments ronds (`50%`, `9999px`) : pastille de statut, pastille « i » (`.info`), spinner
  s'il en a un -> carrés. Exception unique : le spinner peut rester un cercle seulement si le
  rendre carré casse l'animation (sinon carré aussi).
- Contrôles natifs qui gardent un arrondi navigateur (checkbox « Use subagent », éventuels
  radio / select) : les styliser carrés (`appearance: none` + bordure 1px `--ink`, coche en
  `--accent`, focus visible conservé), même taille qu'avant ou plus petite.
- Simplifier : poser une variable `--radius: 0` et l'utiliser partout plutôt que des valeurs
  en dur, pour qu'un futur réglage tienne en une ligne.
- `visual-brief.md`, bullet « A new UI » : remplacer la consigne de radius par « square
  corners everywhere (border-radius 0) » et ajouter « compact density: 13-14px body text,
  tight padding, small controls ».

## Objectif 2 - Compact (densité type outil pro, façon Linear / shadcn « dense »)

Cibles indicatives, à appliquer de façon cohérente (même rythme d'espacement partout, base 4px) :

- Corps de texte : 15px -> 13px, `line-height` 1.5 -> 1.4. Petits textes 11-12px restent
  >= 11px.
- Titre de carte (h2, 30px) -> 20px, poids 600. Titre header (h1) -> 15px. Sous-titre du
  panneau de discussion -> 14px.
- Boutons : hauteur ~28px (`padding` ~4px 10px, 13px). Bouton principal « Send to Agent »
  pareil.
- Options (`.opt`) : padding ~8px 10px, écart entre options 4-6px, chips plus petites
  (11px, padding 1px 6px).
- Cartes / panneaux / header / footer : paddings réduits d'environ 35-40 % (ex. 24px -> 14-16px,
  12px -> 8px).
- Grille : colonne gauche 260px -> 220px ; panneau droit 33vw -> 30vw (min raisonnable pour
  rester lisible).
- Liste de questions à gauche : lignes plus serrées (padding vertical ~6px).
- Textareas : hauteur minimale réduite (~2 lignes).
- Ne rien rendre illisible : contraste et tailles minimales >= 11px ; zones cliquables >= 24px.

## Fichiers à toucher (et seulement ceux-là)

1. `page.html` - bloc `<style>` (et styles inline éventuels). Aucune modif de logique JS ni du
   DOM, sauf si un contrôle natif ne peut être stylé carré qu'avec un attribut / classe.
2. `test/page.e2e.mjs` - seulement si des assertions dépendent de tailles / radius /
   couleurs touchés ; garder la même intention de test.
3. `visual-brief.md` - bullet « A new UI » comme ci-dessus.

## Hors périmètre

`server.mjs`, `markdown.mjs`, `SKILL.md`, palette de couleurs, libellés, comportements.

## Critères de fin

1. `node --check server.mjs && node --check markdown.mjs`
2. `node --test test/*.test.mjs` vert.
3. E2E verts : `page.e2e.mjs`, `manual-visual.e2e.mjs`, `subagent-toggle.e2e.mjs`,
   `listener.e2e.mjs` (Playwright installé hors repo comme la fois précédente).
4. `grep -nE "border-radius:\s*[1-9]|50%|9999px" page.html` ne renvoie aucun arrondi réel
   (seuls `var(--radius)` / `0`, et l'éventuel spinner justifié).
5. Captures 1440x900 clair + sombre, et une à 1280x800, vérifiées : rien ne déborde, rien ne
   se chevauche, le texte ne se coupe pas bizarrement.
6. Résumé final : valeurs changées, éventuelles assertions modifiées.
