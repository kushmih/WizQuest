# Пошук прихованого скарбу — Prototype 0.5

## Запуск локально
Відкрий `index.html` у сучасному браузері або запусти локальний static server.

## Публікація на GitHub Pages
1. Завантаж вміст папки `wizard-quest-v0.5` у репозиторій.
2. У Settings → Pages обери Deploy from a branch.
3. Обери `main` та `/ (root)`, збережи налаштування.

## Перша локація: Кабінет професора
Використано надану ілюстрацію `assets/professor-study.png` та три окремі PNG-вирізки:
- `assets/hotspots/open-book.png` — відкрита книга на столі;
- `assets/hotspots/green-book.png` — зелена книга на полиці;
- `assets/hotspots/locked-drawer.png` — замкнена шухляда.

Інтерактивні області накладаються поверх фону. При наведенні предмет отримує золотисте контурне світіння. Координати задаються у відсотках від розміру сцени, тому масштабуються разом із фоном.

## Налаштування фіналу
У `index.html` знайди `CONFIG`:
```js
const CONFIG={unlockCode:'1234',hidingPlacePhoto:'assets/hiding-place.jpg'};
```
Заміни тестовий код і додай фотографію схованки за вказаним шляхом.

## Структура
- `index.html` — гра та логіка;
- `assets/professor-study.png` — фон першої локації;
- `assets/hotspots/` — вирізані інтерактивні предмети;
- `assets/items/` — іконки інвентарю.

У першій локації рівно три інтерактивні об'єкти. Інші елементи фону декоративні.


## Prototype 0.5.2 — hotspot alignment

The three first-scene PNG cutouts are now rendered as visible image-backed hotspots.
Their positions and dimensions are aligned to the 1536×864 background canvas:

- Open book: x=232, y=478, w=455, h=183.
- Green book: x=26, y=276, w=137, h=135.
- Locked drawer: x=339, y=624, w=322, h=140.

The PNG alpha channels and their original outlines are preserved. The cutouts are scaled with the background scene so their relative placement remains aligned when the scene resizes.


## Prototype 0.6 — Potions Classroom and Match-3

- Added the supplied `assets/potions-classroom.png` background.
- Potions Classroom has exactly three interactive objects: ingredient cabinet, recipe book, and cauldron.
- Ingredient cabinet opens an 8×8 Match-3 game using four colored potion pieces.
- The Match-3 target is 100 points. Scoring: 3-match = 3, 4-match = 5, 5+ = 10, 2×2 square = 8, horizontal+vertical cross = 15.
- After the cabinet challenge, the player can read the recipe and mix 1 green, 3 orange, and 2 purple portions.
- Correct mixing grants Revelio and unlocks the Hall of Memories.


## Prototype 0.7 — potion bottle artwork and animations

- Added the user's transparent PNG potion cutouts (green, orange, purple).
- Generated a blue potion variant from the supplied green bottle for the fourth Match-3 color.
- Match-3 swaps animate with a short movement tween.
- Matched bottles perform a puff/smoke disappearance animation; replacement bottles fall into the board.
- Potion mixing now uses direct clicks on the three bottle images (green ×1, orange ×3, purple ×2).
- Clicking the cauldron opens the current ingredient counts; the player can clear or check the cauldron.
- Bottle artwork has no visible text labels.

- Ingredient quantities persist when the cauldron panel is closed and reopened; they reset only when the adventure is restarted.
- Cauldron status uses potion thumbnails and numeric ratios rather than text labels on the bottles.


## Prototype 0.8 — Match-3 expansion and cauldron click fix

- Fixed cauldron ingredient bottle click targets: bottle buttons explicitly receive pointer/touch events; child images do not intercept clicks.
- Added the newly uploaded illustrated potion bottle as the visual base for Match-3 pieces.
- Created red and teal hue variants from the uploaded bottle, retaining its silhouette and stopper.
- Match-3 board expanded from 8×8 to 9×9.
- Match-3 colors expanded from four to six: green, orange, purple, blue, red, teal.
- Target score increased from 100 to 300.
- Match-3 potion images use `object-fit: contain` and fit entirely within each square cell.

- Removed the opaque checkerboard background from the uploaded Match-3 potion artwork using border-connected background removal; retained the bottle silhouette and internal highlights with transparent PNG output.
- Removed the remaining checkerboard squares trapped in enclosed transparent regions of the uploaded cutout.
- All six Match-3 colors now use the same uploaded potion-bottle silhouette, with only the liquid hue varied for visual consistency.


## Prototype 0.9 — Match-3 logic correction

- Restored the board to 8×8 and set the target to 200 points.
- Increased potion artwork saturation/contrast for more distinct colors.
- Reworked match detection and scoring. Horizontal and vertical runs, 2×2 squares, and connected cross combinations are detected consistently.
- A swap is accepted only if it creates a new match that includes at least one of the two swapped cells. Existing unrelated matches no longer make an invalid move appear valid.
- Initial boards are generated without pre-existing line or square matches and with at least one legal move.
- Cascades are automatically resolved after every clear; dead boards are reshuffled automatically.
- Added a “Потрусити шафу” restart button (resets score and three hints).
- Added three-use hint button that highlights a possible adjacent swap.


## Prototype 0.9.1 — Match-3 swap and bottle-fit fixes

- Match validation now compares the match-cell set before and after a swap and accepts only newly created matches involving one of the swapped positions. This supports extending an existing run across a gap (e.g. 3 same-color bottles + gap + 2 same-color bottles).
- Before accepting a move, the game resolves any pending board matches rather than leaving pre-existing matches in place.
- Restored pointer capture for drag-to-swap and kept click-to-select as an alternative; suppresses the follow-up click after a drag to prevent double handling.
- Restored the previous position-based swap tween (230 ms) and per-new-tile falling animation.
- Reworked match-3 bottle sizing: cropped transparent margins, `object-fit: contain`, full-cell bounds, no image cropping; increased artwork color saturation and brightness.
- Kept the 8×8 board and 200-point goal.


## Prototype 0.9.2 — Opening sweep and scoring phases

- Match-3 starts from a fully shuffled 8×8 board, so pre-existing combinations may appear.
- All matches present before the player's first accepted move are automatically cleared, including opening cascades caused by falling/refilled potions, without awarding points.
- The first accepted player swap activates scoring. The swap-created match and every subsequent cascade caused by gravity/refill award points normally.
- Restarting the shelf resets the score, hints, and first-move scoring phase; opening matches after restart are cleared without points.
- Updated cell appearance to match the supplied square-cell reference: warm gold background, dark rounded border, centered bottle at 88% cell height, `object-fit: contain`.
- Automatic dead-board recovery after the first player move generates a clean board with at least one legal move, avoiding score gains from a random reshuffle.


## Prototype 0.9.4 — Potion palette and tile-fit correction

- Rebuilt all six Match-3 potion variants from the same source bottle, changing only the liquid hue. Corrected the prior incorrect hue mapping where orange/teal looked green and green looked yellow.
- New liquid hues are clearly separated: green, orange, purple, blue, red, and teal.
- Constrained bottle images to 84% of both tile dimensions with `object-fit: contain`, `overflow: hidden`, and `!important` to prevent inherited CSS from stretching or overflowing the bottle. The bottle remains centered and has visible padding inside the square.
- Added a final stable-board verification before releasing input after opening cascades. Initial and opening-cascade matches continue to clear without score until the first accepted player move.


## Prototype 0.9.5 — Five Match-3 colors

- Reduced the Match-3 palette from six colors to five: green, orange, purple, blue, and red. Teal is no longer generated or used on the board.


## Prototype 0.9.6 — visual-only potion update and goal

- Match-3 mechanics from 0.9.5 are frozen; no matching, swapping, scoring, cascade, gravity, hint, shuffle, or opening-clear logic was changed.
- Replaced orange with yellow in the five-color palette.
- Bottle placement follows the supplied square-cell reference: centered, contained within 90% of the tile in both dimensions, with clipping protection.
- Reduced the brightest low-saturation highlights in the potion bulb while preserving bubbles, glass reflections, and bottle silhouette.
- Goal reduced from 200 to 150.


## Prototype 0.9.7 — New potion art, cauldron counts, Revelio gesture

- Replaced the Match-3 bottle artwork with the newly supplied bottle cutout; removed its white background and generated the five existing liquid colors from the new source.
- Added the supplied blank square cell image as the Match-3 tile background. Bottle sizing follows the supplied composite reference: centered, approximately 88% cell height and naturally proportional width.
- Match-3 game logic is unchanged from 0.9.6.
- Cauldron UI now displays only the current amount beside each ingredient bottle; required quantities are no longer displayed in the cauldron.
- Added the supplied Revelio wand-motion diagram and a short movement instruction. Selecting the spell on the Memory Bowl opens the gesture guide before the memory-seal code challenge.
- Updated the outdated score hint text from 300 to 150.


## Prototype 0.9.8 — Memory portrait reveal

- Added a lightly painterly version of the user's supplied couple portrait, preserving the original pose, masks, clothing, bouquet, and green wall.
- The portrait is embedded inside the Memory Bowl, replacing the decorative star.
- The portrait remains hidden until the player performs Revelio; casting the spell fades the portrait into the bowl, then opens the existing four-digit code challenge.
- The portrait remains revealed if the scene is re-rendered.
- Match-3 mechanics remain unchanged from 0.9.7.


## Prototype 0.9.9 — Third room, temporary Match-3 skip, strict tile containment

- Added the user-provided 1536×864 Hall of Memories background as `assets/hall-of-memories.png`.
- Replaced the third-room placeholder with the supplied background image.
- Added separate interactive hotspots for the central Memory Bowl and the four-digit locked chest on the right. The chest directs the player to reveal the memory first, then opens the existing code challenge.
- Added a temporary “Пропустити гру” button to the Match-3 modal. It marks the cabinet task complete and closes the minigame without changing the Match-3 board logic.
- Tightened bottle containment: each bottle image is limited to 82% of the tile height and width, centered with `object-fit: contain`; the tile clips overflow and uses paint containment. This leaves a visible inset from all four cell edges, including during the existing fall/puff animations.
- Match-3 matching, scoring, cascade, gravity, hint and shuffle functions are unchanged from 0.9.8.


## Prototype 0.10.0 — Revelio gesture and hiding-place reveal

- Potion mixing grants the Revelio spell card in the inventory (existing spell item retained).
- In the Hall of Memories, the player must draw the Revelio gesture directly over the Memory Bowl using touch or mouse pointer input. A live blue magical stroke visualizes the gesture.
- Added tolerant normalized trajectory recognition for the gesture: upward stroke, upper-right loop, diagonal down-right finish. Invalid attempts can be retried.
- On success, the supplied couple portrait fades into the bowl with a blue magical glow. The chest remains a separate hotspot and becomes actionable after the portrait is revealed.
- The chest accepts the configured code `0611`.
- Added the user's supplied hiding-place photo as `assets/hiding-place.png`; successful code entry displays that exact photo in the final reveal.
- Match-3 engine remains unchanged from 0.9.9.


## Prototype 0.10.1 — gesture usability polish

- Expanded the Revelio drawing hit area to cover the full Memory Bowl, not just its water ellipse.
- Selecting the Revelio card in the inventory opens its illustrated movement diagram.
- The successful potion-mixing modal now displays the Revelio card illustration and explains that the movement must be drawn on the bowl.
- Suppressed the synthetic click after a pointer gesture so it cannot overwrite the gesture result message.


## Prototype 0.10.2 — portrait crop and minimal chest/final screens

- Changed the portrait crop inside the Memory Bowl to anchor near the top (`object-position: center 8%`) so both faces remain visible in the shallow water ellipse.
- Simplified the chest modal to a code field and an “Відкрити” button only; removed all narrative copy.
- Simplified the final reveal to the hiding-place photo and a compact close/finish control; removed the title and narrative paragraphs.


## Prototype 0.11.0 — Memory Mirror and potion mixing mistakes

- Replaced the Memory Bowl interaction and all related in-game copy with the Memory Mirror. Revelio is now drawn directly on the mirror surface; the portrait fades into the mirror with blue magical light.
- Added a freestanding oval gold-framed mirror overlay in the Hall of Memories. This is a transitional visual over the previous room background; replace `assets/hall-of-memories.png` with a newly generated mirror-room background using the updated prompt.
- Updated the spell-card instructions, scene descriptions, error feedback, and hint text to refer to the mirror.
- Potion mixing now permits adding more than the required quantity. Overfilling causes a failed mixture and requires restarting.
- Renamed the reset control to “Почати змішування знову”; it clears all three ingredient counters.
- Correct recipe proportions remain unchanged: 1 green, 3 orange, 2 purple.
- Match-3 engine remains unchanged.


## Prototype 0.12.0 — remove memory vial, allow potion overfill, integrate final room art

- Removed the obsolete Memory Vial from the inventory and item naming. The useful clue formerly found with it is now simply a note inside the unlocked desk drawer; no vial is awarded.
- Fixed the potion click handler so every click increments the selected ingredient counter without capping it at the recipe quantity. Overfilling is now represented accurately in the visible counter.
- Failed-mix feedback now includes the current ingredient counts; the restart button clears all three counters.
- Replaced `assets/hall-of-memories.png` with the user's uploaded 1536×864 Hall of Memories background.
- Removed the extra CSS-generated mirror frame. The portrait overlay and Revelio gesture hotspot are aligned to the mirror's existing reflective glass in the new background.
- Repositioned the chest hotspot to the chest in the new room background.
- Match-3 logic and scoring were not changed.


## Prototype 0.13.0 — portrait fit and full restart

- Replaced `assets/memory-portrait.png` with the newly uploaded oval portrait, removing only the connected white canvas background and preserving the dark oval image and people.
- Updated the portrait overlay to display the supplied image at full aspect ratio, without cropping or adding an opaque background.
- Fixed scene restart: `showScene()` now clears stale inline background image/size/position/repeat properties before rendering a scene. This prevents the Hall of Memories background from persisting over the first room after restart.
- Restart now also closes any open modal, resets the revealed-portrait state, clears the Match-3 hint timeout and resets transient Match-3 flags.
- Match-3 scoring, matching rules, potion mixing and story progression were not otherwise changed.


## Prototype 0.14.0 — refreshed first-room and mirror artwork

- Replaced `assets/memory-portrait.png` with the latest uploaded oval portrait.
- Replaced `assets/hotspots/green-book.png` and `assets/hotspots/locked-drawer.png` with the newly supplied first-room object cutouts.
- Removed only the near-white background connected to each image's outer canvas and softened the alpha edge, preserving white details inside the artwork.
- Kept the first-room background, hotspot coordinates and sizes, mirror placement, gameplay logic, and all other assets unchanged.


## Release v0.15.0 — GitHub Pages

- Updated the Memory Mirror portrait to the latest user-provided revision.
- Removed the temporary Skip button from the Match-3 mini-game, including its event handler.
- Packaged the site with `index.html` at the archive root so it can be deployed directly to GitHub Pages.
- No Match-3 rules, scoring, mixing rules, room hotspots, or story progression were intentionally changed.

### Publish on GitHub Pages

1. Create a new GitHub repository (or use the intended existing repository).
2. Upload the **contents** of this archive to the repository root: `index.html`, `assets/`, and `README.md` must be at the top level.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main` and folder `/ (root)`, then save.
6. Wait for the Pages deployment workflow to finish. The public URL will be shown in **Settings → Pages**.

This is a static site; no build command or backend server is required.


## Release v0.16.0 — Revelio gesture repair and hidden Match-3 bypass

- Reworked Revelio input to tolerate natural finger/mouse traces rather than requiring a near-exact geometric template. It still expects the recognizable sequence: start lower-left, move upward, curve to the right, finish down-right.
- Draws the trace directly over the mirror and supports pointer input on mouse and touch devices.
- Fixed the mirror hotspot's click handler, which referenced a variable scoped inside another function.
- Restored a hidden Match-3 bypass: click the same bottle/tile five consecutive times. No visible Skip button is added. On the fifth click, the normal ingredient-claim step appears.
- Match-3 scoring, match detection, board size, potion mixing and story sequence are otherwise unchanged.


## Release v0.17.0 — make Revelio gesture forgiving

- Replaced the strict geometric gesture matcher with a tolerant directional recognizer.
- No longer requires exact start/end corners, a prescribed loop shape, or normalized template similarity.
- A gesture is accepted when it is a visible continuous stroke that rises and then turns right/down; small taps and nearly straight vertical strokes are ignored.
- Drawn trace is aligned to the actual mirror hotspot bounds.
- No Match-3 rules, hidden five-click bypass, potion mixing, story progression, or room assets were changed.


## Release v0.18.0 — Revelio fail-safe

- Added a counter for failed Revelio gesture attempts.
- After five failed gestures, the mirror automatically reveals the portrait and unlocks normal progression.
- Successful manual casting still works immediately and resets the failed-attempt counter.
- No Match-3 mechanics, five-click shortcut, potion mixing, chest code, or room assets were changed.


## Release v0.19.0 — recipe text cleanup

- Removed the parenthetical bottle-colour hints from the recipe shown to the player.
- Ingredient names and required quantities remain unchanged.
- Mixing logic and internal ingredient-to-bottle mapping are unchanged.


## Release v0.20.0 — portrait layout and revised room progression

- Rebuilt the three room backgrounds for exact 1080 × 2424 portrait format.
- Replaced the professor's study, potions classroom and memory hall backgrounds with the supplied portrait artwork.
- Added supplied cutout layers for the professor's book, green recipe book, drawer, potions shelf, potions worktable, recipe book and treasure chest.
- Room I now requires the player to read the professor's note, find the recipe in the green book, retrieve a key from the unlocked drawer, and use it on the locked desk drawer to obtain the potions-room key.
- Entry to Room II is offered only after both the recipe and room key have been found.
- Room III now positions the supplied portrait within the mirror and the supplied chest cutout over the chest in the portrait background.
- Existing Match-3, potion mixing, Revelio gesture recognition, five-failure Revelio fallback, chest code 0611 and final hiding-place photo are retained.


## Asset update v0.20.1

- Replaced the Room I professor's study background with the newly supplied artwork.
- Replaced the Memory Mirror portrait with the newly supplied couple portrait; the pale outer matte is feathered to transparency so it blends into the mirror.
- No game logic, puzzle rules, hotspots, or progression were changed.


## Asset update v0.20.2

- Replaced the cutout image used by the unlocked-drawer hotspot in Room I with the newly supplied drawer artwork.
- Removed the white matte and retained transparent, anti-aliased edges.
- No hotspot coordinates, interaction logic, or progression logic were changed.


## Asset update v0.20.3

- Replaced the Memory Mirror portrait with the latest supplied couple photo.
- Converted the pale feathered outer background to transparency while retaining the photo and soft vignette.
- No room backgrounds, hotspots, game rules, or progression logic were changed.


## Asset and layout update v0.20.4

- Shifted the Memory Mirror portrait slightly down and right.
- Softened the portrait perimeter with a feathered oval alpha mask.
- Preserved the underlying portrait reveal animation and quest logic.


## Memory Mirror refinement v0.20.5

- Shifted the portrait further right and down (14% horizontal, 18% vertical transform).
- Expanded the feathered oval alpha transition for a softer, more gradual blend into the mirror.
- Kept the portrait reveal animation and all puzzle/game logic unchanged.


## Code-entry response update v0.20.6

- Added a special response for codes 1305 and 1405: “Не все так просто, код - не дата весілля =)) підказка не в грі”.
- Correct chest code 0611 and final reveal behavior remain unchanged.
