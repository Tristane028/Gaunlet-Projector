# Gauntlet Projector

## Brief

- **Goal**: show a graphene-composite gauntlet (fingertips to about 3/4 up the forearm, no claws), worn over a real
  hand and arm, that works as a projector: certain hand motions bring up different displays. Shown as a blueprint
  with honest numbers.
- **Audience**: non-experts, who should get it from the exploded view and the gesture cards, and engineers or
  professors, who should be able to check the specs and read the code.
- **Showpiece**: the exploded wireframe gauntlet lying sideways (elbow left, fingertips right), rolling about the
  arm at 12°/s with pills above and below on dashed leaders. Its look is an original plated mechanical arm:
  overlapping forearm bands, jointed fingers, knuckle hinges and a geared wrist ring. It takes general ideas from
  movie prosthetic arms but copies no character's design, emblem or name. The hand (fingers, knuckle hinges, hand
  plates) is drawn in one piece, and the wrist ring and forearm are pulled apart from it.
- **Design direction**: the "Technical Wireframe" layout from the Dec 2, 2026 FUI Template Scout report, in the
  Kestrel Kinematics page structure, in layout H3: a wide stage with a specs strip above the arm and the gesture
  cards below it, and a narrow right column for cost, the projected display (zoomable) and the note.
  Three looks with the same layout: Wireframe (grayscale, default), Observatory and Mission.
- **Data and claims**: two designs. "Goal" is targets only. "Realistic" is what parts sold today could build.
  Sources for the realistic numbers:
  - brightness ≈30 lm: MicroVision PicoP laser-scanning engine; eye-safe class 2 laser output is about 17 lm
  - power ≈5 W: Ultimems HD309D1 MEMS projection module datasheet (up to 5.5 W)
  - gesture accuracy ≈90%: Li et al. 2024, graphene strain-sensor sleeve, over 90% on six arm gestures
  - battery time = 10 Wh ÷ ≈5 W ≈ 2 h
  - weight and every cost row are rough estimates, not quotes, and the page says so
- **Conventions**: one `index.html`, styles and script inline, Google Fonts only (Exo 2, JetBrains Mono).
  Prettier: `npx -y prettier@3.3 --tab-width 4 --print-width 120 --trailing-comma es5 --write index.html`.
  Plain comments in Tristan's voice. Follow the fui-page rules.
- **Done means**: one screen with no scrolling at 1366×720 in all three looks, no panel overflow, no console
  errors, each zoomable panel checked, Prettier run, work on a branch for Tristan to merge.
