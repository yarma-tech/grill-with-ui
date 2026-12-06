# PLAN - Thème neutre façon shadcn/ui (noir, blanc, gris)

## Objectif

Remplacer le look actuel de la page d'interview (crème `#f7f4ee`, terracotta `#9a3a26`, titres
serif « Iowan Old Style ») par le look du thème par défaut de shadcn/ui, palette **zinc /
neutral** : fond blanc pur, texte quasi noir, gris pour tout le reste, bordures fines, radius
réguliers, une seule famille sans-serif. Même chose en thème sombre (zinc sombre de shadcn).

Le projet reste **sans dépendance ni build** : on ne charge pas shadcn (React + Tailwind, besoin
d'un build). On reprend ses **design tokens** dans les variables CSS existantes et on ajuste
les quelques règles qui portent l'identité actuelle (serif, couleurs codées en dur).

Les prototypes du bouton Visualize doivent suivre le même langage visuel quand le sujet est une
nouvelle UI.

## Fichiers à toucher (et seulement ceux-là)

1. `page.html` - le bloc `<style>` uniquement (+ attributs `style=` inline s'il y a des
   couleurs codées en dur dans le HTML ou le JS). Aucune modif de logique JS.
2. `test/page.e2e.mjs` - mettre à jour les assertions de couleur codées en dur (l.202
   `rgb(227, 238, 229)`, l.330 `rgb(61, 107, 74)`, et toute autre valeur liée à l'ancienne
   palette) vers les nouvelles valeurs. Ne pas affaiblir les tests : garder la même intention
   (ex. « le choix sélectionné a un fond distinct », « tag Recommended change de couleur »),
   juste les nouvelles valeurs exactes.
3. `visual-brief.md` - bullet « A new UI » de la section Prototype : remplacer « Neutral
   palette » par une consigne explicite de style shadcn/ui zinc (voir § Visualize ci-dessous).
4. `design/index.html` - seulement si ce fichier reproduit la palette de la page ; sinon ne pas
   y toucher.

## Tokens cibles (valeurs shadcn/ui, thème zinc)

Clair / sombre, à poser via `light-dark(clair, sombre)` comme aujourd'hui :

| Variable | Rôle | Clair | Sombre |
|---|---|---|---|
| `--bg` | fond de page | `#ffffff` | `#09090b` |
| `--panel` | cartes, panneaux | `#ffffff` | `#09090b` (séparés par bordure) ou `#18181b` si le contraste de structure l'exige |
| `--ink` | texte principal | `#09090b` | `#fafafa` |
| `--ink-2` | texte secondaire | `#52525b` | `#a1a1aa` |
| `--ink-3` | texte tertiaire / muted | `#71717a` | `#71717a` |
| `--rule` | bordures | `#e4e4e7` | `#27272a` |
| `--hover` | survol / muted bg | `#f4f4f5` | `#27272a` |
| `--accent` | primaire (boutons pleins, liens, focus) | `#18181b` | `#fafafa` |
| `--accent-soft` / `--accent-line` | fonds / bordures liés à l'accent | `#f4f4f5` / `#d4d4d8` | `#27272a` / `#3f3f46` |
| `--on-fill` | texte sur fond plein | `#fafafa` | `#18181b` |

Statuts et sémantique : rester **quasi monochrome**. La couleur n'est gardée que là où elle
porte un sens indispensable, et en version désaturée :

- `--ok*` (réponse choisie / succès) : passer en neutres. Choix sélectionné = fond `#f4f4f5`
  (sombre `#27272a`) + bordure `#18181b` (sombre `#fafafa`) + texte plein. `--ok-pulse` gris.
- `--stage*` (actions staged, en attente d'envoi) : neutres aussi, distingués par bordure
  pointillée ou plus épaisse plutôt que par l'ambre.
- `--warn-soft` (bannière d'erreur) et `--careful*` (importance « Decide carefully ») :
  garder une teinte rouge sobre façon `destructive` shadcn : texte `#dc2626` / `#f87171`,
  fond `#fef2f2` / `#2a1215`, bordure `#fecaca` / `#7f1d1d`.
- `--taste*` (importance « Your call ») : neutre, distingué par libellé / style (ex. italique
  ou bordure pointillée), plus de violet.
- `--check-ink`, `--skim-ink` : gris (`#3f3f46` / `#71717a`, sombre `#d4d4d8` / `#a1a1aa`).
- Chips de notation (`--chip-g`, `--chip-x`, `--chip-p`) : seul endroit où la couleur reste,
  car elle code bon / mitigé / mauvais. Versions très sobres type shadcn badge outline :
  vert `#15803d` sur `#f0fdf4` bordure `#bbf7d0` ; ambre `#a16207` sur `#fefce8` bordure
  `#fef08a` ; rouge `#b91c1c` sur `#fef2f2` bordure `#fecaca`. Sombre : encres `#4ade80` /
  `#facc15` / `#f87171` sur fonds `#052e16` / `#2a2306` / `#2a1215` bordures `#14532d` /
  `#713f12` / `#7f1d1d`.

Typo et formes :

- Supprimer le serif : `--serif` pointe vers la même pile que `--sans` (ou remplacer ses usages
  par `--sans`), avec titres en `font-weight: 600` et `letter-spacing: -0.01em` à `-0.02em`
  sur les gros titres (h1 header, h2 de carte 30px).
- `--sans` : `"Geist", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`.
  Aucune police chargée par le réseau (la page doit rester 100 % locale / offline).
- Radius : boutons et inputs `6px`, cartes et panneaux `8px` à `10px`, chips `9999px` ou `6px`
  (cohérent partout).
- Boutons : variante primaire = fond `--accent`, texte `--on-fill`, sans bordure ; variante
  secondaire/outline = fond `--panel`, bordure `--rule`, survol `--hover`. Hauteur ~36px.
- Focus visible : anneau `box-shadow: 0 0 0 2px var(--bg), 0 0 0 4px #a1a1aa` (sombre `#52525b`)
  sur boutons, options, inputs, textarea.
- Ombres : au plus `0 1px 2px rgba(0,0,0,.05)` sur les cartes. Pas d'ombre lourde.
- Le pastillon « i » (`.info`) et la lettre d'option (`.opt .k`) perdent l'italique serif :
  sans-serif, `font-weight: 600`.

## Visualize (`visual-brief.md`)

Remplacer le bullet « A new UI » par :

> - **A new UI** with nothing to match: the fidelity of a good wireframe, styled like
>   shadcn/ui's default zinc theme: white background, near-black text (`#09090b`), zinc greys
>   for secondary text and borders (`#71717a`, `#e4e4e7`), black primary buttons, 6px radius on
>   controls and 8-10px on cards, thin 1px borders, at most a faint shadow, one sans-serif
>   system font stack (Geist, Inter, then system). No colour except where meaning needs it
>   (errors, status). No decoration the design did not decide.

Ne pas toucher aux règles « no network requests » ni au cas « change to an existing app »
(le look de l'app existante reste prioritaire).

## Hors périmètre

- Aucune modif de `server.mjs`, `markdown.mjs`, `SKILL.md`, de la logique JS de `page.html`, de
  la structure du DOM, des libellés ou des comportements.
- Pas de nouvelle dépendance, pas de build, pas de police web.

## Critères de fin

1. `node --check server.mjs && node --check markdown.mjs`
2. `node --test test/*.test.mjs` vert.
3. E2E vert avec la Playwright préinstallée :
   `PLAYWRIGHT_PKG=<chemin vers @playwright/test/index.mjs> node test/page.e2e.mjs`, puis
   `manual-visual.e2e.mjs`, `subagent-toggle.e2e.mjs`, `listener.e2e.mjs`. Si Playwright n'est
   pas trouvable localement, `npm install --no-save @playwright/test@1` dans un dossier temporaire
   hors repo et pointer `PLAYWRIGHT_PKG` dessus.
4. `grep -nE "#(f7f4ee|9a3a26|16130f|1e1a15|ece7dd|5d4a86|b8791f)" page.html` ne renvoie rien
   (ancienne palette disparue), et `grep -n "Iowan" page.html` ne renvoie rien.
5. Contraste texte / fond >= 4.5:1 pour `--ink`, `--ink-2`, `--ink-3` sur `--bg` et `--panel`,
   dans les deux thèmes ; encres des chips >= 4.5:1 sur leur fond.
6. Résumer à la fin les valeurs changées et les assertions de test modifiées.
