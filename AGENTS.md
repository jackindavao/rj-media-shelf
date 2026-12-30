# MediaDog project instructions

These instructions apply to the entire repository. Read `CODEX_CONTEXT.md`,
`DECISIONS.md`, and `STATUS.md` before continuing any project work.

## Repository roles

- This repository (`MediaDog`) is the publishing repository.
- The GitHub remote is `https://github.com/jackindavao/rj-media-shelf.git`.
- The published site is `https://jackindavao.github.io/rj-media-shelf/`.
- Build and publish the Filipino reading project under `filipino/`.
- Use `../TagaDog/Sources/sample_vocab.tsv` as the vocabulary reference. Do not
  move the source of truth into this repository unless the user asks.

## Working rules

- Preserve the existing static-site approach: plain HTML and shared CSS, with no
  build step or dependency installation unless a later requirement truly needs it.
- Preserve unrelated user changes. Check `git status` before editing.
- Treat the child reader and adult guide as a pair. Each new module belongs in
  `filipino/module-NN/`, with illustrations in `filipino/assets/module-NN/`.
- Update `filipino/index.html` when adding a module.
- Keep English translations and explicit teaching notes out of the child story;
  put them in the adult guide.
- Use the available `imagegen` skill for new story illustrations. Read its
  instructions first. Use earlier module art as character/style references,
  inspect every output, copy final assets into the repository, and optimize them
  for the web. Do not leave project-referenced assets only in Codex's generated
  image directory.
- The recurring visual designs are: Dorothy with brown braided pigtails, blue
  bows, white puff-sleeve blouse, blue skirt, and silver shoes; Toto as a small
  shaggy black terrier; Tik-Tok as a short, round, friendly copper clockwork man
  with a wind-up key; a tiny yellow bird wearing a red floppy hat; and Princess
  Ozma as a gracious young ruler with long dark wavy hair, a narrow gold circlet
  with one emerald, an emerald-and-ivory dress with restrained gold-leaf
  embroidery, and green slippers; Ozma may change dresses when the story calls
  for it, but preserve her hair, emerald circlet, green slippers, emerald accent,
  and gracious identity; and Polychrome as a slender fairy-like girl
  about Dorothy's height, with long pearly silver-blonde hair carrying a pastel
  sheen, a flowing layered translucent rainbow dress, pale slippers, and no crown.
- Button-Bright's recurring design is a cheerful young boy slightly shorter than
  Dorothy, with tousled sandy-blond hair, a cream sailor blouse with navy collar
  and cuffs and bright brass buttons, navy knee-length shorts, cream socks, brown
  boots, and a small round navy sailor cap.
- Trot's recurring design is a cheerful girl about Dorothy's age, with
  shoulder-length dark-auburn hair held by a sea-green ribbon, a sea-green
  sailor-style dress with a cream collar, and sturdy brown shoes.
- Captain Bill's recurring design is a short, stout, friendly elderly sailor,
  bald on top with a scraggly reddish fringe of whisker beneath his chin, merry
  blue eyes, a cream sailor shirt with a broad navy collar, a short navy peacoat,
  wide trousers, and exactly one clearly wooden lower leg. Omit the pipe.
- Professor Wogglebug's recurring design is a tall, friendly, upright beetle-like
  scholar with two legs, four hands, two antennae, gentle spectacles, a brilliant
  patchwork formal coat in red, yellow, blue, and green, and a small satchel.
- Scarecrow's recurring design is a tall, gentle straw man with a soft tan cloth
  face, friendly painted features, a floppy blue-green hat, patched moss-green
  coat, warm brown trousers, and straw visible at the collar and cuffs. Keep the
  design original and avoid film-specific details.
- The yellow bird's recurring friend is a tiny warm-red bird of the same scale,
  wearing a yellow floppy hat. Keep the reciprocal colors unmistakable: yellow
  bird/red hat and red bird/yellow hat.
- Ozma's recurring kitten is small and unmistakably feline, with fluffy rose-pink
  fur, slightly deeper pink ears and nose, bright green eyes, four normal paws,
  and one tail.
- Use original watercolor-and-colored-pencil storybook illustrations. Avoid
  film-specific likenesses, text embedded in images, watermarks, duplicate
  characters, and unexplained visual discontinuities.
- Dorothy wears a single unbraided brown ponytail with a blue ribbon from
  Module 21 onward at RJ's request; keep her recognizable face and silver shoes.
- Dorothy's own pale pink kitten joins in Module 22; its violet ribbon
  distinguishes it from Ozma's rose-pink kitten.
- Do not rely on generated illustrations as diagrams for precise procedures.
  Verify essential visual clues against the finished art; use an accurate
  diagram or recommend an adult demonstration when needed.
- Keep the Filipino prose accurate, natural, and readable. Verify exact running
  word counts programmatically rather than estimating.
- When displaying or reading HTML in PowerShell, specify UTF-8. Garbled terminal
  output such as `â†` is an encoding-display issue; do not replace correct UTF-8
  punctuation in the files with mojibake.
- The TagaDog Git repository may trigger a dubious-ownership warning under a
  different Windows account. Read its files directly where possible; if Git
  inspection is necessary, use a per-command safe-directory option instead of
  changing global Git configuration without authorization.

## Private textbook study guides

- Keep photographed textbook source pages and experimental family study guides
  under `../TagaDog/Sources/`; do not publish them through MediaDog unless the
  user explicitly asks.
- For vocabulary comparisons, use `../TagaDog/Sources/sample_vocab.tsv` plus
  all Filipino story and question material in the already completed modules.
  Describe omitted items as “previously encountered,” not necessarily mastered.
- Separate genuinely new roots, concepts, idioms, or meanings from new forms of
  familiar word families. Exact surface-form subtraction is only a candidate
  pass; review Filipino morphology and context manually.
- Transcribe the photographed text faithfully and translate it in short aligned
  chunks. If textbook wording is awkward or nonstandard, preserve the printed
  wording and add a restrained adult note rather than silently rewriting it.

## Video and Roblox shelves

- The root `index.html` is the current 25-item video shelf. Preserve each retired
  shelf under `videos/edition-NN/` and link it from the current shelf.
- Keep the adult research records in the ignored local `Sources/` directory.
  `Sources/selection_criteria.md` governs videos and
  `Sources/roblox_selection_criteria.md` governs Roblox experiences.
- Publish the Roblox pilot under `roblox/`. Roblox experiences are mutable: do
  not call one fully approved until an adult has played its current version and
  checked content maturity, social features, monetization, stopping points, and
  behavior on RJ's Windows 11 laptop.
- RJ uses Roblox and Roblox Studio on a Windows 11 laptop with keyboard and mouse.
  The older Huawei tablet remains relevant to the video and reading sites only.
- Distinguish typing instruction from speed practice. A timer or falling-letter
  game is a supplement to explicit home-row and finger-placement instruction,
  and Roblox chat is never a typing exercise.
- Favor experiences with legible mechanics that invite a creator's-eye question.
  Early Studio projects remain tiny, private, adult-supported, and explainable;
  never paste opaque AI code, complete games, or arbitrary free models.

## Calibration rules for future modules

- Consult both the original reference and the family’s private
  `../TagaDog/Sources/cumulative_vocab.tsv` when checking stories and
  questions. Preserve repetitions and inflections; do not edit or publish it.
- Check each card question against its page without reading other cards.
  Supply referents in the question. Use hearts for a quick win and spades
  for a modest stretch, keeping all four answerable in isolation.

- Do not raise the reading level merely because the preceding module succeeded.
- Default to 12 story pages, about 250–265 running Filipino words, seven
  illustrations, and six discussion questions unless reader evidence supports a
  deliberate change.
- The established routine is three new pages per day for four days, rereading all
  preceding pages before the new pages.
- Introduce roughly 10–15 genuinely new words per story, supported by plot,
  repetition, and pictures. Reuse familiar words and morphology in new contexts.
- Let contextual comprehension do grammar teaching. The adult guide may explain
  patterns, but the child reader should remain a story rather than an exercise.
- Protect enjoyment and comprehension. English answers, pointing, echo reading,
  shared reading, or alternating lines are all acceptable.
- Use reader feedback recorded in `CODEX_CONTEXT.md` as evidence, not as generic
  praise to be discarded.

## Verification and publishing

Before publishing a material site update:

1. For a reading module, confirm the intended page, word, illustration, and
   question counts. For catalogs, confirm item counts and exact destinations.
2. Check all local `href` and `src` references.
3. Serve the site locally and confirm HTTP 200 for the library, reader, guide,
   and representative image assets.
4. Inspect the library and reader visually at a narrow tablet/mobile width and,
   when useful, desktop width.
5. Run `git diff --check` and review `git status` and the staged diff summary.
6. Commit only project files, push `main` to `origin`, wait for GitHub Pages, and
   verify the live library, reader, and guide return HTTP 200.
7. Update `STATUS.md` whenever the restart point materially changes.
