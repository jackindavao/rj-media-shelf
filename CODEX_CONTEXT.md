# RJ's Media Shelf project context

Last updated: 2026-12-30

## Project family

MediaDog now publishes three related finite, adult-curated resources from one
plain-HTML GitHub Pages repository:

- the current 25-item video shelf at the site root;
- the calibrated Filipino shared-reading library under `filipino/`; and
- an 11-experience Roblox play-test shelf plus a creator path under `roblox/`.

The common design principle is a small human-chosen front door in place of an
infinite algorithmic feed. The video and reading sites must remain usable on an
older Huawei MediaPad T3. RJ plays Roblox and uses Roblox Studio on the adult's
Windows 11 laptop with keyboard and mouse.

## Video shelf status and interests

Video Edition 1 is preserved at `videos/edition-01/`. Video Edition 2 replaces
the root shelf with 25 new selections. It responds to RJ's interest in anatomy
and physiology (beginning with how fingernails grow), her enjoyment of
Filipino-language hero programs, and her enjoyment of melodic vocal music.

The narrow music allowance favors familiar school, folk, choral, traditional,
or educational songs chosen for singable melody, harmony, language, and age-
appropriate words. It is not a general opening to commercial music feeds.

## Roblox status and device

The first Roblox shelf is deliberately a pilot bench, not a list of permanent
approvals. Its 11 exact experiences cover exploration, puzzles, planning,
building, pleasure-first platforming, coding trials, and typing practice. Every
one begins as “play together first” because live content, chat, monetization,
ownership, and mechanics can change.

The family's Windows 11 keyboard-and-mouse setup is a positive fit for touch
typing and Roblox Studio. The Typing Game is labeled practice rather than
instruction. A structured tutor should teach home row, assigned fingers, and
accuracy first; short falling-letter or timed rounds can then supply enjoyable
practice. Never use open chat as a typing drill.

The creator path begins with a private one-room garden game: build an environment,
test after tiny changes, add one seed-collection behavior, and use AI only for
small explainable steps. At age eight, the adult handles setup, account safety,
publishing, and code review while RJ owns design and testing decisions.

## Goal and audience

This is a continuing, individually calibrated Filipino reading project for RJ,
an eight-year-old Grade 3 girl in the Philippines. The adult reading with her is
an English speaker who can use a detailed guide but is not assumed to know every
Filipino word or inflection. RJ hears Filipino at school and has a good ear for
natural pronunciation.

The project is meant to make Filipino reading enjoyable and comprehensible while
quietly building vocabulary and grammatical pattern recognition. It is not a
worksheet series, a formal assessment, or an imitation of a school textbook.

## Current product

The project is a static GitHub Pages library:

- Library: `filipino/index.html`
- Shared styles: `filipino/styles.css`
- Module 0 child reader: `filipino/module-00/index.html`
- Module 0 adult guide: `filipino/module-00/guide.html`
- Module 1 child reader: `filipino/module-01/index.html`
- Module 1 adult guide: `filipino/module-01/guide.html`
- Module 2 child reader: `filipino/module-02/index.html`
- Module 2 adult guide: `filipino/module-02/guide.html`
- Module 3 child reader: `filipino/module-03/index.html`
- Module 3 adult guide: `filipino/module-03/guide.html`
- Module 4 child reader: `filipino/module-04/index.html`
- Module 4 adult guide: `filipino/module-04/guide.html`
- Module 5 child reader: `filipino/module-05/index.html`
- Module 5 adult guide: `filipino/module-05/guide.html`
- Module 6 child reader: `filipino/module-06/index.html`
- Module 6 adult guide: `filipino/module-06/guide.html`
- Module 7 child reader: `filipino/module-07/index.html`
- Module 7 adult guide: `filipino/module-07/guide.html`
- Module 8 child reader: `filipino/module-08/index.html`
- Module 8 adult guide: `filipino/module-08/guide.html`
- Module 9 child reader: `filipino/module-09/index.html`
- Module 9 adult guide: `filipino/module-09/guide.html`
- Module 10 child reader: `filipino/module-10/index.html`
- Module 10 adult guide: `filipino/module-10/guide.html`
- Module 11 child reader: `filipino/module-11/index.html`
- Module 11 adult guide: `filipino/module-11/guide.html`
- Module 12 child reader: `filipino/module-12/index.html`
- Module 12 adult guide: `filipino/module-12/guide.html`
- Module 13 child reader: `filipino/module-13/index.html`
- Module 13 adult guide: `filipino/module-13/guide.html`
- Module 14 child reader: `filipino/module-14/index.html`
- Module 14 adult guide: `filipino/module-14/guide.html`
- Module 15 child reader: `filipino/module-15/index.html`
- Module 15 adult guide: `filipino/module-15/guide.html`
- Module 16 child reader: `filipino/module-16/index.html`
- Module 16 adult guide: `filipino/module-16/guide.html`
- Module 17 child reader: `filipino/module-17/index.html`
- Module 17 adult guide: `filipino/module-17/guide.html`
- Module 18 child reader: `filipino/module-18/index.html`
- Module 18 adult guide: `filipino/module-18/guide.html`
- Illustrations: `filipino/assets/module-00/` through
  `filipino/assets/module-26/`
- Modules 19–26 follow the same `filipino/module-NN/index.html` and
  `guide.html` pairing. See STATUS.md for the current release.

Live library: <https://jackindavao.github.io/rj-media-shelf/filipino/>

The site targets ordinary browsers, including an older Huawei MediaPad T3 tablet
running Android 7. It therefore deliberately uses simple HTML/CSS and has no
framework, package manager, or build pipeline.

## Vocabulary reference

The reference file is `../TagaDog/Sources/sample_vocab.tsv`. It contains 415 rows
with these effective fields:

1. An unlabeled marker column
2. Tagalog headword
3. Tagalog example sentence
4. English example sentence
5. English meaning

Some early rows have `y`, `n`, or `c` markers and most later rows are blank. Their
meaning is undocumented; do not infer or expose a meaning without evidence. The
reference is useful for identifying familiar headwords, but stories may and
should contain grammatical words and inflected forms absent as exact headwords.
The adult guides explicitly document the most important unlisted story forms.

## Module 0: calibration and observed result

Title: *Dorothy at ang Pulang Sumbrero*

- 12 pages
- 253 running Filipino words
- 7 illustrations
- Simple missing-object problem and solution
- Repeated searching, location phrases, colors, and related verb forms

The family used this routine: for four days, they read three new pages and then
reread all preceding pages, finishing on day four. The adult guide was consulted
as needed to verify vocabulary.

The user's report after repeated readings is crucial calibration evidence:

- Every page felt just right—neither too easy nor too hard.
- After a few iterations over several days, RJ read and understood the story about
  as well as she would have in English.
- After one or two readings, she followed the main problem and solution in detail
  without needing the English translation.
- She recognized repeated words in new places, including `biglang` and several
  inflections related to `hanap` and `tulong`.
- She understood location phrases such as `sa ilalim`, `sa tabi`, and `sa taas`.
- The family used echo reading, reading together, and alternating lines. No single
  method was declared best. Alternating lines was interesting because RJ corrected
  the adult's pronunciation, showing that she has an ear for Filipino from school.
- Attention and enjoyment did not fall. She loved the story, especially the
  illustrations.
- She understood the story, inferred verb forms/tenses correctly from context, and
  answered the questions correctly in both English and Filipino.
- About 10–15 story words seemed genuinely new, which the user judged appropriate.
- The length, complexity, setting, subject, illustrations, and adult guide were all
  judged exactly right.

Interpretation: Module 0 validated contextual, “surreptitious” grammar learning.
Success is a reason to preserve the level and method, not to accelerate abruptly.

## Module 1: observed result

Title: *Dorothy at ang Munting Binhi*

- 12 pages
- 260 running Filipino words
- 7 illustrations
- Six discussion questions, including two gentle causal/“why” questions
- Nature-and-patience plot: find a seed, compare possible locations, plant it,
  water it, wait, see it sprout, and eventually see a flower
- Familiar anchors include the same characters, garden, location language,
  `hanap`, `tulong`, `biglang`, colors, and short dialogue
- Contextual new forms include `nakita`, `itatanim`, `naghukay`, `inilagay`,
  `tinakpan`, `diniligan`, `naghintay`, `inalagaan`, `tumubo`, and `lumaki`

Module 1 intentionally matched Module 0's level and four-day routine. The user's
report confirmed that this was again the right choice:

- RJ explained why the first two planting places were rejected and why the third
  was chosen.
- She connected `itatanim` with the later planting and `tumubo` with the sprout in
  story context. The user correctly did not assume that this proves explicit
  knowledge of the `i-`/`-um-` contrast.
- The rejection of the place under the tree became the most predictable frame.
- She retold the planting sequence from the pictures.
- The two causal questions felt just right and did not interrupt the story.
- The three-new-pages-plus-rereading rhythm continued to hold attention.
- She loved all the art, with the final flower-and-bird illustration probably her
  favorite.
- Difficulty and the approximately 10–15 new words remained exactly right.
- She continued to infer inflected forms naturally from context.

The only new support request was occasional uncertainty about word stress for the
adult reader. A Filipino-speaking nephew records the stories, which remains the
best pronunciation model. Module 2's guide adds a concise adult-only stress key.

## Module 2: observed result

Title: *Dorothy at ang Munting Tulay*

- 12 pages
- 258 running Filipino words
- 7 illustrations
- Six discussion questions
- Cooperative bridge-building plot: find a stranded turtle, reject a short branch
  and slippery stones, build a wood-and-rope bridge, test it, and cross safely
- Contextual transfer includes familiar `inilagay` plus `tatawid`/`tumawid`
- Adult guide includes the usual translation, vocabulary, grammar, and answers,
  plus practical stress guidance and a marked key for important story words

The user's report again confirmed the calibration:

- RJ explained why the branch and stones were rejected and why the finished
  bridge was safer.
- She connected `tatawid` with `tumawid` and transferred familiar `inilagay`
  into the construction sequence.
- She retold the construction order from both the pictures and the story and
  understood why Toto tested the bridge before the turtle crossed.
- The pronunciation key was useful. Recordings by the Filipino-speaking nephew
  were particularly valuable to the adult reader, who noticed that final stress
  is more common in Filipino than his Spanish-based expectation had suggested.
- The four-day cumulative rhythm still held attention. Difficulty and the roughly
  10–15 new words again felt exactly right, and enjoyment remained very high.
- The illustration of Toto testing the bridge was probably the favorite.
- RJ noticed that the two long branches in the preceding construction image
  initially seemed to run perpendicular to the wood pieces rather than beneath
  them. A closer look prompted a useful discussion of the ropes as support, but
  future construction art should make intended spatial relationships immediately
  unambiguous.

## Module 3: observed result

Title: *Dorothy at ang Munting Awit*

- 12 pages
- 263 running Filipino words
- 7 illustrations
- Six discussion questions
- Music-and-listening plot: a little bird forgets its song; a loud waterfall is
  rejected; leaves, river water, Tik-Tok's ticking, quiet waiting, and patient
  friends help the melody return
- Contextual transfer includes `aawit`/`umawit`, `makikinig`/`nakinig`, and
  `nakalimutan`/`naalala`
- The adult pronunciation support is retained and expanded in response to the
  successful use of the Module 2 key and the nephew's fluent recordings

The user's report confirmed strong comprehension and enjoyment while adding an
important vocabulary calibration:

- RJ explained why the waterfall was rejected and retold the leaves, river, and
  Tik-Tok sound sequence.
- She inferred the timing of `aawit`/`umawit` and `makikinig`/`nakinig` from
  context. Without a formal lesson, she and the adult noticed that the story's
  `-um-` forms often referred to completed events and doubled early syllables to
  events that had not happened yet. This is valuable pattern recognition but not
  yet a general grammar rule.
- `nakalimutan`/`naalala` was understandable, though not clearly predictable.
- The reason for patient silence was obvious from context and ordinary good
  manners even though the story did not explicitly state it.
- Every sound idea was clear from the illustrations. RJ especially liked the
  first lantern-hanging picture and continued to love all the art.
- The expanded pronunciation key was definitely useful with the fluent recording.
- The four-day cumulative rhythm remained right and enjoyment stayed very high.
- Using a deliberately conservative method that counts different inflections as
  different words, the adult counted roughly 50 unfamiliar forms. The story was
  manageable, but future modules should not exceed that load and should preferably
  tighten it.

## Module 4: observed result

Title: *Dorothy at ang Saranggolang Dilaw*

- 12 pages
- 256 running Filipino words
- 7 illustrations
- Six discussion questions
- Kite-making and safe-location plot: make a yellow kite; reject low branches
  beneath the trees; reject dangerously strong wind beside the river; wait; then
  choose an open hill with gentle wind
- Contextual transfer includes `gagawa`/`gumawa`, `lilipad`/`lumipad`, familiar
  `inilagay`, and visible changes such as `lumakas`/`humina`
- Only 34 unique surface forms are absent from both the TSV and Modules 0–3, and
  many of those are ordinary grammatical words or transparent members of familiar
  families; the genuinely new conceptual cluster is much smaller
- The adult guide explicitly treats RJ's morphology observation as an excellent
  hypothesis while noting that Filipino verb aspect cannot be reduced to
  “`-um-` means past” or “reduplication means future”

The user's report confirmed that the tighter lexical calibration worked:

- RJ identified the kite's paper, sticks, string, and tail and explained both
  rejected locations.
- She explained why the hill worked in English. She can form simple Filipino
  phrases spontaneously but not yet full sentences; this is a production-stage
  observation, not a comprehension problem.
- She connected `gagawa`/`gumawa` and `lilipad`/`lumipad`, understood
  `lumakas`/`humina` and `umangat`/`bumaba`/`tumaas`, and easily retold the kite's
  movement.
- The adult counted about 30 unfamiliar surface forms. Module 4 felt a little
  easier than Module 3 but not too repetitive, confirming that roughly 30 is a
  productive current target.
- The pronunciation key remained very useful. The Filipino-speaking nephew heard
  RJ read and judged her pronunciation mostly right and entirely understandable.
- The four-day cumulative rhythm continued to hold attention and enjoyment
  remained very high.
- The illustration above page 10 was the favorite. RJ accurately noticed that,
  despite the prose, the bird was not actually clapping and Tik-Tok was not
  actually dancing. Future illustrated actions named in the text must be literal,
  not merely suggested by a generally joyful pose.

## Module 5: observed result

Title: *Dorothy at si Ozma sa Landas ng mga Ilaw*

- 12 pages
- 257 running Filipino words
- 7 illustrations
- Six discussion questions
- Princess Ozma asks the friends to help evening visitors find the palace garden;
  wind defeats paper arrows, darkness defeats low white stones, and a tested line
  of high bright lanterns succeeds after Ozma corrects one dark gap
- 34 unique surface forms are absent from both the TSV and Modules 0–4, the same
  programmatic level that corresponded to roughly 30 unfamiliar forms in Module 4
- Contextual transfer includes `darating`/`dumating`, familiar construction and
  location language, and visible result states such as `nakaturo`, `dumilim`, and
  `maliwanag na`
- The adult guide introduces optional natural sentence recasting from RJ's correct
  Filipino phrases while continuing to accept English explanations fully
- Page 9 literally shows Dorothy, Ozma, Tik-Tok, and the bird clapping for Toto;
  page 12 literally shows the bird singing and Tik-Tok dancing

Ozma's original recurring design is a gracious young ruler slightly taller than
Dorothy, with long dark wavy hair, a narrow gold circlet with one emerald, an
emerald-and-ivory dress with restrained gold-leaf embroidery, and green slippers.
She is an active collaborator rather than a ceremonial guest.

The user's report confirmed that Module 5 met its goals:

- RJ appreciated Ozma's inclusion and understood her active role, both failed
  markers, the need for high bright lanterns, Toto's test, and Ozma's correction.
- She connected `darating` and `dumating`, understanding that the former event
  had yet to happen and the latter had happened. Her useful “anything with
  `ating`” hypothesis should be refined gently toward the shared base `dating`,
  since unrelated `ating` also means “our.”
- She retold the procedural sequence in English. English remains full evidence of
  comprehension.
- The adult counted 34 unfamiliar surface forms, confirming that the current
  roughly 30–34 band is right.
- The optional recast examples were useful, but spontaneous adult recasting is
  not workable: the adult reader does not speak Filipino, and the fluent adult in
  the home does not reliably supply elementary Filipino forms on demand.
- Future guides should therefore provide exact short Filipino answers and small
  complete models that can be used verbatim, without requiring either adult to
  improvise.
- Text and art agreed well. RJ questioned how a bird could clap; future prose
  should name only characters physically suited to a visible action rather than
  forcing a magical explanation unnecessarily.
- Pronunciation support, the four-day rhythm, and enjoyment all remained strong.
  The final celebration was the favorite because it showed “their happy faces and
  their happy success.”

## Module 6: observed result

Title: *Dorothy at si Polychrome sa Munting Bahaghari*

- 12 pages
- 264 running Filipino words
- 7 illustrations
- Six discussion questions, each with a two-to-five-word Filipino answer model
- Polychrome arrives after rain and helps the friends make a small natural rainbow:
  drops beneath a shaded tree lack sunlight, bucket drops in sunlight are too
  large and fall too quickly, and fine airborne water succeeds when the Sun is
  behind the viewers
- 32 unique surface forms are absent from the TSV and Modules 0–5, closely matching
  the programmatic novelty level that yielded practical counts of 30–34
- The guide replaces improvised recasting with an exact answer bank offering both
  the shortest useful phrase and a short complete sentence
- The story also tests viewpoint: Dorothy moves, loses the colors, returns to the
  correct place, and sees them again

Polychrome's original recurring design is a slender fairy-like girl about
Dorothy's height, with long pearly silver-blonde hair carrying a soft pastel
sheen, a flowing layered translucent dress in rainbow colors, pale slippers, and
no crown. She is a knowledgeable collaborator whose explanations connect each
attempt to its visible result.

The user's report confirmed that Module 6 worked:

- RJ loved Polychrome and made her own colored drawing based on the illustrations.
- She understood both failed attempts, all three successful conditions, the
  water-size contrast, and Dorothy's move-away-and-return test.
- The short answer models were very helpful, and she sometimes chose or produced
  a short Filipino answer voluntarily.
- The adult counted about 38 unfamiliar forms, possibly including earlier forms.
  This remained manageable but should not prompt a higher target.
- The remaining question difficulty is adult confidence when an answer differs.
  Future guides should attach an evidence page and printed either/or prompt to
  each answer so correction never depends on improvised Filipino.
- Every pictured action and spatial relationship agreed with the prose.
- The nephew reports that RJ's pronunciation is doing fine. The four-day rhythm
  and enjoyment remain strong.

## Module 7: observed result

Title: *Dorothy at si Polychrome sa Larawan para kay Ozma*

- 12 pages
- 260 running Filipino words
- 7 illustrations
- Six short-answer questions with exact evidence pages and neutral either/or
  rereading prompts
- Dorothy, Tik-Tok, and Polychrome mix red, yellow, and blue paint into orange,
  green, and violet, then finish a garden picture for Ozma
- 27 unique surface forms are absent from the TSV headword column and Modules
  0–6, below the preceding module's programmatic novelty count
- Contextual transfer includes `hahaluin`/`hinalo`,
  `makakagawa`/`nakagawa`, and `nanatili`/`mananatili`
- Polychrome explicitly remains with the friends at both the beginning and end

The user's report confirmed that Module 7 worked extremely well:

- RJ strongly enjoyed Polychrome staying and connected the painting story with
  her own drawing.
- She easily remembered all three mixtures and retold who made each new color and
  painted each part.
- She appeared to connect `hahaluin`/`hinalo` and
  `nanatili`/`mananatili`; the family also enjoyed the sound resemblance between
  `hahaluin` and “Halloween.”
- The evidence pages and either/or prompts gave the adult confidence, and RJ
  voluntarily used some short Filipino answers.
- The practical unfamiliar-form count was about 29, including transparent new
  inflections of familiar words. This remains the right level.
- RJ noticed many changing details among the paint illustrations. The user values
  these discrepancies as invitations to read critically and does not want every
  harmless inconsistency eliminated. Essential plot and science evidence must
  still remain clear.
- Pronunciation support, the four-day rhythm, and enjoyment remained strong. The
  final palace picture was the favorite.
- The successful page routine is now: RJ reads one page in Filipino, then the
  adult asks a question about that page. RJ often answers simply in Filipino and
  always can answer well in English.
- Because the adult does not speak Filipino, every future guide should supply
  three or four natural Filipino questions and model answers for each page. These
  should be varied options across rereadings, not a required quiz battery.
- The user strongly endorses embedding real knowledge—such as rainbow conditions
  and color mixing—when it strengthens rather than interrupts fantasy and
  language learning.
- RJ requested Professor Wogglebug for a future appearance.

## Module 8: observed result

Title: *Dorothy at si Propesor Wogglebug at ang Susing Bakal*

- 12 pages
- 255 running Filipino words
- 7 illustrations
- Six end-of-story questions plus 36 natural page questions—three per page—with
  exact model answers
- Professor Wogglebug arrives with a locked gift for Ozma, loses its tiny iron
  key in the grass, and helps the friends find it by testing a magnet
- The comparison among wood, stone, iron, and Tik-Tok's copper hand teaches that
  magnets attract certain metals rather than all metals
- 22 unique surface forms are absent from the TSV headword column and Modules
  0–7; the genuinely new conceptual cluster remains compact
- Contextual transfer centers on `dumidikit`/`dumikit`, with familiar searching,
  location, testing, and result frames

Professor Wogglebug's original recurring design is a tall, friendly, upright
beetle-like scholar with two legs, four hands, two antennae, gentle spectacles,
and a brilliant patchwork formal coat in red, yellow, blue, and green. He carries
a small satchel and bows politely. This preserves Baum's broad literary identity
as a highly magnified, thoroughly educated, brightly dressed insect while making
the particular design original to this series.

The user's report confirmed that Module 8 worked extremely well:

- RJ liked Wogglebug and his practical role; the gentler, less pompous treatment
  suited her.
- She understood why the key was difficult to find, why a magnet helped, all four
  material tests, and the important distinction that magnets do not attract every
  metal. This connected well with her current Grade 3 work on metals.
- She connected `dumidikit` with `dumikit` and also brought in `pandikit`.
- The practical unfamiliar-form count was 28, again in the productive range.
- Three page questions were very useful and encouraged more Filipino answers.
  Four choices per page would provide welcome variety on cumulative rereadings.
- The adult and RJ now alternate Filipino lines and then paraphrase each line's
  meaning in English. The explicit purpose is to confirm a mental picture rather
  than mere accurate pronunciation; exact translation is not required.
- Each session also includes the current cumulative pages and one complete older
  module. This remains enjoyable and creates substantial fluent rereading.
- Harmless illustration differences remain useful for critical reading. RJ
  immediately noticed Wogglebug's varying limb count; no science fact was
  obscured.
- Pronunciation support, the four-day rhythm, and enjoyment remained strong. She
  resisted selecting one favorite picture because she liked them all.

## Module 9: observed result

Title: *Dorothy at si Propesor Wogglebug at ang Munting Telepono*

- 12 pages
- 266 running Filipino words after the contact-word correction
- 7 illustrations
- Six end-of-story questions plus 48 natural page questions—four per page—with
  exact model answers
- Wogglebug returns with two paper cups and string. Loose string fails, taut string
  touching a branch carries only a broken message, and taut unobstructed string
  carries a clear invitation to Ozma through an open gate.
- The science sequence accurately shows the cup bottom vibrating and a taut,
  freely vibrating string carrying that motion to the second cup.
- 28 unique surface forms are absent from both the TSV and Modules 0–8 after the
  contact-word correction.
- Contextual transfer includes familiar `iniunat` and the visible relationship
  between `nayanig` and `panginginig`.
- The guide explicitly validates line-by-line Filipino-to-English paraphrase as
  a comprehension check, while suggesting that familiar pages sometimes expand
  the meaning span to two or three lines or a whole page before retelling.

The user's report confirmed that Module 9 worked very well:

- RJ understood both failed string tests, both successful conditions, the cup-to-
  string vibration sequence, and Polychrome's route through the gate.
- The `dikit` family did not transfer naturally because “sticking” did not fit a
  string merely touching a branch. This was an accurate objection. The story now
  uses `sumasayad`/`sumayad`; `dikit` remains correct for magnetic sticking.
- Four questions per page were highly useful. RJ often tries short Filipino
  answers, while English remains consistently complete; full spontaneous
  Filipino sentences are not yet expected.
- On familiar pages she prefers a meaning check after two or three lines. One
  targeted page question can recover a detail without returning to constant
  interruption.
- Sessions remain near thirty minutes. Older-module rereading is helpful for
  retention but may be partial or rotated rather than extending the session.
- The adult counted 42 unfamiliar forms, including familiar and transparent
  items. It remained manageable but does not justify increasing the level.
- Harmless visual variation still prompts humor and critical reading; essential
  science and spatial facts remained clear. Stress cues, four-day rhythm, and
  enjoyment remained strong, and RJ again chose all illustrations as favorites.

## Module 10: observed result

Title: *Dorothy at si Propesor Wogglebug sa Dula ng mga Anino*

- 12 pages and exactly 265 running Filipino words
- 7 original 1200×800 illustrations
- Six end questions plus 48 natural page questions with exact short answers
- Wogglebug brings a lantern, white cloth, and paper bird. A bird beside the
  lantern produces no shadow; between light and cloth it does. Moving it toward
  the lantern enlarges the shadow, and moving it away reduces the shadow.
- Toto's large silhouette and Wogglebug's four-hand tree turn the experiment into
  a performance for Ozma.
- 27 unique surface forms are absent from the TSV and Modules 0–9.
- Contextual morphology centers on `ilalapit`/`inilapit`, `inilayo`,
  `lumaki`/`lumiit`, and `lumitaw`/`lumilitaw`.
- The guide explicitly protects the roughly thirty-minute ceiling, treats older
  stories as a rotating reread library, and uses one targeted question after a
  two- or three-line meaning check to recover lost detail.

The user's report confirmed that Module 10 worked extremely well:

- RJ understood the failed shadow position, correct lantern-object-cloth order,
  shadow-size changes, Toto's interruption, and Wogglebug's four-hand tree.
- She explained both shadow rules in both English and Filipino and connected
  `ilalapit`/`inilapit` and `lumaki`/`lumiit` in context.
- The corrected `dikit`/`sayad` distinction is now clear.
- She attempts the page questions in Filipino. `Sino`, `nasaan/saan`, and easier
  concrete `ano ang` questions produce immediate answers; on harder questions she
  often comes close. Future banks should use easy patterns as a launch point, not
  remove the harder reasoning questions.
- Two- or three-line meaning checks plus one targeted question continue to work.
  The thirty-minute ceiling and rotating older stories remain appropriate.
- The practical unfamiliar count was 34, explicitly including older words not yet
  solidly learned. This measures retention as well as novelty and remains in the
  established successful band.
- RJ enjoys identifying harmless text-art differences. The illustrations remain
  valuable for teaching critical thought as well as reading; essential science
  relationships were clear.
- Pronunciation support, the four-day rhythm, and enjoyment remained strong. She
  especially enjoyed Toto's return, and the shadow-play illustration before page
  11 was her favorite.

## Module 11: observed result

Title: *Dorothy at ang Bangkang Luwad*

- 12 pages and exactly 265 running Filipino words
- 7 original 1200×800 illustrations
- Six end questions plus 48 natural page questions with exact short answers
- The same lump of clay sinks as a solid ball, floats when reshaped into a broad
  hollow boat, rides lower with added stones, and sinks when the third stone lets
  water enter over the rim.
- The friends redesign the boat with greater width and higher sides, limit the
  load, and use it to carry a yellow flower to Ozma while Toto runs around the
  pond.
- 29 unique surface forms are absent from the TSV and Modules 0–10.
- Contextual morphology centers on `lulutang`/`lumutang`/`lumulutang` and
  `lulubog`/`lumubog`, with visible contrasts in `mas mababa`, `mas malapad`, and
  `mas mataas`.
- The guide uses quick `sino`, `saan`, and concrete `ano` questions as successful
  Filipino launch points before optional causal or sequence questions.

The user's report confirmed that Module 11 worked extremely well:

- RJ explained why the same clay sank as a ball and floated as a hollow boat,
  retold all three shaping actions, and understood the changing load, waterline,
  overload, incoming water, and redesign.
- She connected `lulutang`/`lumutang`/`lumulutang` and
  `lulubog`/`lumubog` in context.
- The practical unfamiliar count was about 45, again including earlier words not
  yet secure. Comprehension and enjoyment remained high, so the response is to
  tighten first appearances without changing the successful story scale.
- `Sino` questions are usually easiest. Static-position `saan/nasaan` questions
  are also easy, while questions combining an action, object, and location are
  more demanding. Concrete `ano` questions with one subject are easier than
  those carrying both action and object. This is productive language-development
  evidence, not a comprehension deficit.
- An easier question sometimes helps with a harder causal question. Two- or
  three-line meaning checks remain appropriate even though they do not verify
  every word; cumulative rereading appears to fill the gaps.
- Essential science was exceptionally clear in the art. RJ still enjoys finding
  harmless changes, especially Wogglebug's variable number of arms and apparent
  height.
- Pronunciation support, four-day rhythm, thirty-minute sessions, and enjoyment
  remain strong. The family has missed only one or two days since Module 0. The
  illustration after page 4 was the favorite.
- RJ misses Polychrome and the yellow bird. She also named Tin Woodman and
  Button-Bright as characters she likes.

## Module 12: observed result

Title: *Dorothy at ang Tubig na Umakyat*

- 12 pages and exactly 261 running Filipino words
- 7 original 1200×800 illustrations
- Six end questions plus 48 natural page questions with exact short answers
- Polychrome and the yellow bird return immediately. Tin Woodman makes his first
  appearance with three drooping white flowers and an active role in the test.
- Equal amounts of clear, red, and blue water create a controlled comparison.
  Nothing changes after a few minutes; afternoon observations reveal colored
  streaks inside two stems and matching color at two flowers' petal edges, while
  the clear-water flower remains white.
- 23 unique surface forms are absent from the TSV and Modules 0–11, deliberately
  below Module 11's programmatic count after the practical count rose to about 45.
- Contextual morphology centers on `aakyat`/`umakyat`/`umaakyat`.
- The page-question bank distinguishes static location from action-location
  questions and uses `sino` and concrete `ano` questions as the easiest entry
  points without removing harder reasoning.
- Tin Woodman's original recurring design is a friendly human-height woodsman
  built entirely from articulated brushed-silver plates, with neat rivets,
  cylindrical limbs, a small funnel-shaped cap, kind eyes, a gentle smile, and a
  heart-shaped embossed chest panel.

The user's report confirmed that Module 12 worked extremely well:

- RJ warmly welcomed Polychrome, the yellow bird, and Tin Woodman. The original
  yellow bird is now explicitly documented as a project-created recurring friend,
  not a claimed Baum character.
- She understood the descriptive reason drooping flowers needed water, the equal
  clear/red/blue setup, the need to wait, the three final petal outcomes, the
  colored route through the stems, and the clear-water flower's value as evidence.
  No abstract Grade 3 explanation such as osmotic pressure is needed.
- She connected `aakyat`, `umakyat`, and `umaakyat` in context, though
  productive control is not assumed.
- `Sino` and static `nasaan` questions remained easiest. The page questions
  were especially successful: she answered most in Filipino, sometimes by
  quoting the relevant phrase, and appeared more confident approaching harder
  questions after an easy one.
- The family's first encounter with a page still includes translating every word.
  On rereading, two- or three-line meaning checks remain preferable to line-by-line
  interruption, with an occasional word check as needed.
- The practical unfamiliar count was 35 and explicitly included vocabulary from
  the Filipino page questions. Future calibration therefore counts story-only
  first appearances and the added question-bank forms separately.
- The adult suggested combining stress cues with the vocabulary-and-patterns
  table. Future guides should use one integrated table rather than duplicate the
  same words in a separate pronunciation key.
- Random review with cards numbered 1–12 has made older-module reading more fun:
  RJ draws a page, reads it out of sequence, and answers one or two printed
  questions. Use this only after a story is familiar in order.
- Science, art, rhythm, pronunciation support, and enjoyment remained strong.
  The final palace scene with Ozma, the flowers, and the bird on Tin Woodman's
  shoulder was the favorite. Harmless visual discrepancies continue to reward
  close reading.

## Module 13: current module

Title: *Dorothy at si Button-Bright sa Apat na Landas*

- 12 pages and exactly 265 running Filipino words
- 7 original 1200×800 illustrations
- Six end questions plus 48 natural page questions with exact short answers
- Button-Bright joins as a cheerful young traveler lost among four similar paths.
  Dorothy demonstrates a flat compass; Button-Bright actively orients the map,
  identifies east, leads the group, and repeats the check at a second fork.
- The navigation sequence keeps the science visible: the red needle settles
  toward magnetic north, the map's north arrow is aligned with it, east lies to
  the right on the oriented map, and a second check prevents a guessed turn.
- 15 unique story surface forms are absent from the TSV and Modules 0–12. The
  page-question bank and model answers add 13 first-appearance forms, for 28
  across the Filipino reading-and-question package.
- Contextual morphology centers on `liliko`/`lumiko` and
  `umiikot`/familiar `umikot`.
- The guide merges pronunciation cues into the vocabulary table and explicitly
  validates the family's random-card review for already familiar modules.
- Button-Bright's recurring design is a cheerful young boy slightly shorter than
  Dorothy, with tousled sandy-blond hair, a cream sailor blouse with navy collar
  and cuffs and bright brass buttons, navy knee-length shorts, cream socks,
  brown boots, and a small round navy sailor cap.

## Module 13: observed result

The user's report confirms that Module 13 remained well calibrated:

- RJ welcomed Button-Bright and the returning yellow bird and understood the full
  map-and-compass sequence, including map alignment, east, and checking again.
- `liliko`/`lumiko` and `umiikot`/`umikot` are becoming clearer but remain a work
  in progress. Her Grade 3 textbook now teaches verb aspect with the traditional
  headings `pangnagdaan`, `pangkasalukuyan`, and `panghinaharap`. Connect those
  labels to visible story events without implying that one affix always equals
  one English tense.
- The practical unfamiliar count, including questions, was about 25. She usually
  answers page questions in Filipino, often by selecting a page phrase; the end
  questions remain harder.
- The combined vocabulary-and-stress table works better than separate sections.
- Review now uses an ordinary deck: value selects the page and suit selects one
  of four questions. This adds a successful game element.
- RJ correctly objected that the palace visible in several backgrounds weakened
  the lost-path problem. Productive discrepancies may invite close reading, but
  art must not reveal the answer or contradict a necessary plot/science condition.
- The first illustration was her favorite. Rhythm, pronunciation support, and
  enjoyment remain strong.

## Module 14: module specification

Title: *Dorothy at ang Tatlong Piraso ng Yelo*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 end questions,
  and 48 page questions.
- Three equal pieces compare uncovered ice in sun with uncovered ice in shade,
  then uncovered and cloth-wrapped ice side by side in the same shade. The cloth
  slows heat entering; it does not create cold.
- The visible sequence supports `matutunaw` (predicted), `natutunaw` (in
  progress), and `natunaw` (complete). The adult guide maps these gently to both
  DepEd's `kontemplatibo/imperpektibo/perpektibo` labels and the textbook's
  traditional future/present/past-like headings.
- There are 30 programmatically new story surface forms; the Filipino page-
  question bank adds 10. Many are transparent forms from familiar families.
- The four-suit review key is hearts/question 1, diamonds/question 2,
  clubs/question 3, spades/question 4; ace–queen select pages 1–12 and kings are
  wild cards.

## Module 14: observed result

The user's report adds a necessary limit to the otherwise successful Module 14:

- RJ understood the visible sequence and the sun-versus-shade comparison, but the
  insulation/control-variable reasoning was only superficial and required a long
  English discussion of heat.
- The end questions exceeded the science knowledge and, in places, the Filipino
  sentence complexity needed for the main reading goal. They remained useful to
  the adult but were not useful as required child questions.
- She understood all three `tunaw` forms from context without needing to name or
  analyze the morphology. School grammar labels did not improve comprehension.
- The practical unfamiliar count including questions was about 30. Filipino
  answers, combined stress support, art, and enjoyment remained strong.
- The fixed four-suit game remained workable, but its value is conditional on
  feeling like play rather than an assessment.
- The four-day rhythm is no longer a requirement. School exams and the natural
  flow of a story may justify fewer or more new pages on a given day.

## Module 15: current module

Title: *Dorothy at ang Tatlong Nawawalang Pahina*

- 12 pages, exactly 259 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 optional page questions.
- Polychrome's three picture-book pages blow away. The friends retrieve them from
  beneath a bench, a rose branch, and beside the pond, then order three visible
  Toto-and-blue-ball events and finish the book for Ozma.
- The module deliberately contains no prerequisite science concept. Its inference
  work is limited to concrete search locations and a child-accessible picture
  sequence.
- There are 31 programmatically new story surface forms beyond the TSV and
  Modules 0–14; the Filipino page-question bank adds 9. Many are transparent
  members of familiar families.
- The guide changes the working routine from line-by-line translation to
  meaning-first supported reading: uninterrupted chunks, brief gist checks,
  selective clarification of load-bearing words, and occasional translation
  samples.
- The page-question bank remains to protect the non-Filipino-speaking adult from
  improvising incorrect questions. It is explicitly a menu, not a checklist.

## Module 15: observed result

- Uninterrupted reading worked exceptionally well. After three pages, RJ's
  English retell was effectively a complete line-by-line translation, so routine
  exact translation added no diagnostic information.
- Three new pages remains RJ's own strong preference. She then chooses nine to
  twelve older pages through the value-and-suit card game, usually answering one
  printed question per page. Preserve this because it is voluntary and produces
  substantial rereading.
- A five-session module now fits naturally: four sessions of three new pages and
  a fifth session for end questions, retelling, or favorite pages.
- Contextual action forms were understood without morphological analysis.
  Filipino page answers continue to improve; end questions remain harder.
- The practical unfamiliar count was about 38 including older or duplicate
  forms. Art, pronunciation support, rhythm, and enjoyment remained strong.

## Module 16: current module

Title: *Dorothy at ang Munting Parada*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 optional page questions.
- Ozma plans a garden parade. Toto's rushing breaks the line; Tik-Tok's drumbeat
  coordinates the group; Polychrome's ribbons catch on a branch; Dorothy helps
  free them; and the friends complete the parade together.
- The plot is concrete and social rather than scientific. Its main inferences
  concern order, pace, rhythm, stopping, and cooperation.
- There are 32 programmatically new story surface forms beyond the TSV and
  Modules 0–15, including transparent forms of familiar roots.
- The guide explicitly preserves RJ's three-page-plus-cards choice and treats a
  fifth session as consolidation. Gist retelling is the default comprehension
  check; exact translation is selective.
- A private, ignored offline copy of the complete Filipino library is maintained
  under `offline/RJ-Filipino-Reading-Library/` with a matching ZIP for copying to
  an Android tablet. It excludes private textbook materials.

## Module 16: observed result

- Comprehension was complete: parade roles, the failed fast attempt, the
  drumbeat, the ribbon problem, and the two-person solution were all understood.
- The paired forms remained clear from context without a grammar lesson.
  Uninterrupted three-page reading produced a detailed retell; one selective
  translation check found only a minor verb misunderstanding.
- RJ still actively chooses three new pages because she enjoys the card-and-suit
  review. She now often reads fifteen to twenty total pages within thirty
  minutes, and remembers enough context to move among old stories freely.
- All page-question types now receive Filipino answers, although `sino` and
  static `saan` are immediate while `ano ang ginawa` requires more construction.
- The fifth session makes the end questions more approachable. The practical
  unfamiliar count was about 38. Pronunciation, art, rhythm, and enjoyment
  remained strong.
- The offline copy prompted voluntary independent reading outside the regular
  shared session. Protect this as untested pleasure reading.

## Module 17: observed result

Title: *Dorothy at ang Tatlong Pahiwatig*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 card-compatible page questions.
- Three clues lead Dorothy, Toto, Button-Bright, and the yellow bird from the
  fountain to sparkling white stones, a hollow tree, a false woodpecker sound,
  and Tin Woodman's workshop. The final gift is a garden book cart for Ozma.
- The plot is narrative and concrete. It practices clue order, careful looking,
  careful listening, and rejecting one plausible but incorrect answer.
- There are 27 programmatically new story surface forms beyond the TSV and
  Modules 0–16; the Filipino page-question bank adds 5 more.
- The guide preserves the reader-chosen three-page opening, fifteen-to-twenty-page
  voluntary session range, card review, fifth-day questions, and selective
  translation. Independent tablet reading remains entirely free of testing.
- RJ enjoyed the story and understood the complete clue order, path choice, and
  false lead. The paired forms remained clear in context, uninterrupted reading
  still produced a detailed retell, and selective translation found no important
  missing detail.
- She continued to choose three new pages followed by card review and usually
  reached fifteen to twenty total pages in thirty minutes, sometimes including a
  useful real-world detour such as watching what a woodpecker does. The end
  questions were easy enough that no fifth session was needed.
- Filipino answers now rarely require English. The practical unfamiliar count
  was about 32. Independent reading continued voluntarily both offline and online.
- The first end question's causative `ipinahanap` was grammatical but obscured
  who instructed and who searched. It has been rewritten with both roles explicit,
  and future question banks should avoid similarly unnecessary agent ambiguity.
- RJ requested mathematics, science, and cat books in the garden cart, a red bird
  in a yellow hat as a friend for the yellow bird in the red hat, and Ozma's pink
  kitten. All three requests structure Module 18.

## Module 18: current module

Title: *Dorothy at ang Apat na Uri ng Aklat*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 card-compatible page questions.
- Tin Woodman's garden cart gains story, mathematics, science, and cat books.
  Button-Bright makes four picture markers; easy examples establish the system;
  then a cat-covered counting book requires the friends to inspect its contents
  and revise the kitten's first placement.
- The tiny red bird in a yellow floppy hat and Ozma's fluffy pink kitten appear
  for the first time and both perform useful story actions.
- There are 29 programmatically new story surface forms beyond the TSV and
  Modules 0–17; the Filipino page-question bank adds 6 more.
- The guide preserves uninterrupted chunks, selective translation, reader-chosen
  card review, optional fifth-day questions, and untested independent reading.
- The final art uses four visibly marked cart sections and mechanically aligned
  wheels. The opening cart is empty; the ending cart is visibly full and sorted.

## Module 18: observed result

- RJ enthusiastically accepted the red bird as the yellow bird's continuing
  companion and welcomed the pink kitten. She understood all four categories,
  the easy examples, the misleading cat cover, and the look-inside rule.
- Uninterrupted three-page reading continued to produce a detailed retell.
  Filipino answers are increasingly original, no fifth session was needed, and
  voluntary independent reading continued.
- The family now previews roughly ten new or rusty items before each three-page
  group with the small VocDog flash-card app. This efficiently reduces lookup
  interruptions. Preserve it as a two-to-four-minute recognition preview using
  useful phrases as well as single words; do not require mastery before reading.
- RJ typically chooses three new pages and roughly ten to twelve card-selected
  familiar pages. The practical unfamiliar count was about 45 including older
  unsettled forms.
- The Module 18 page-5 marker text has been corrected from `mga bilang` to
  `mga hugis` to match the existing mathematics-marker art. Secondary art
  variation remains welcome, but core evidence named in prose should agree.
- RJ requested that the red bird remain, observed that Ozma needed a new dress,
  and confirmed that the full literary Oz cast and settings may be used freely.

## Module 19: observed result

Title: *Dorothy at ang Paanyaya kay Scarecrow*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 card-compatible page questions.
- Dorothy and the two birds deliver Ozma's invitation to Scarecrow in a cornfield.
  The birds first hesitate, then approach after Dorothy's reassurance. A gust
  carries the invitation away; a ribbon-only false clue fails; the birds' view
  from above reveals the paper between the rows.
- There are 22 programmatically new story surface forms beyond the TSV and
  Modules 0–18. The question bank adds 17, many transparent forms.
- The adult guide adds four optional three-page VocDog warm-up menus and makes
  their purpose explicit: quick recognition that protects story flow, not
  vocabulary mastery before reading.
- Scarecrow's recurring original design is a gentle straw man with a soft tan
  cloth face, friendly painted features, floppy blue-green hat, patched
  moss-green coat, brown trousers, and straw at collar and cuffs.
- Ozma wears a new sapphire-blue, ivory, and rose dress while retaining her dark
  hair, emerald circlet, green slippers, and established identity.
- RJ enjoyed Scarecrow and the continuing bird pair, understood the entire
  invitation search, and again produced a nearly line-by-line retell after an
  uninterrupted three-page reading. Selective translation exposed no important
  missed detail.
- The VocDog preview is now demonstrably reader-owned: RJ asked for it when the
  adult began without it. Keep it near ten new or rusty items and one or two
  minutes, with phrases only when a phrase carries the picture.
- The Module 19 end questions introduced two avoidable problems. `Nag-atubili`
  did not match the story's explicit fear, and `sapat` was both unpreviewed and
  under-specified. Both published questions have been rewritten with concrete
  story language.
- RJ connected `sa pagitan` with `gitna` by asking to reopen Module 4 and finding
  the earlier sentence herself. Treat this as evidence that rereading is building
  a network of meanings rather than isolated translations.
- RJ requested Trot and Captain Bill, approved invented Oz places and supporting
  characters, and asked for continued variety among ordinary adventures, making
  stories, and small real-knowledge stories.

## Module 20: current module

Title: *Dorothy, Trot, at ang Parisukat na Buhol*

- 12 pages, exactly 265 running Filipino words, 7 illustrations, 6 optional end
  questions, and 48 card-compatible page questions.
- Dorothy, wearing a new violet dress, meets Trot and Captain Bill at the original
  Lake of Lilies. A picnic blanket opens, Trot's first same-direction knot twists
  loose, and the girls make and test a flat square knot by reversing the second
  crossing.
- The knot is explicitly limited to a light bundle and excluded from tying or
  lifting a person. It is a concrete making story, not a safety or load-bearing
  knot lesson.
- There are 36 programmatically new story surface forms beyond the TSV and
  Modules 0–19, and the page-question bank adds only 3. Many are names,
  transparent familiar-family forms, or inflections; the genuinely new lexical
  cluster is concentrated around the picnic bundle, rope, knot, and boat trip.
- Trot's recurring design is a same-age girl with shoulder-length dark-auburn
  hair, sea-green ribbon, sea-green sailor dress, cream collar, and brown shoes.
- Captain Bill's recurring design is short, stout, bald on top, friendly, with a
  reddish chin-whisker fringe, navy sailor clothes, and exactly one wooden lower
  leg; the pipe is omitted.
- Module 20 was published and verified live on November 20, 2026 in commit
  `5b67c7d`.

## Module 20 feedback and Module 21

- RJ liked Trot, Captain Bill, Dorothy’s violet dress, and the bird pair. The
  practical unfamiliar count was about 53, including rusty forms. The family
  read the module twice. A cord demonstration succeeded where the prose and
  illustrations did not: the rope paths in the pictures were not valid knot
  diagrams. The guide now acknowledges this. Do not test procedural knowledge
  from artwork that cannot show the procedure correctly.
- Keep the short recognition preview near ten useful items. Phrase cards are
  welcome whenever helpful, not only for phrases with a single visual referent.
  RJ currently often prefers one page at a time and may choose current-module
  card review first; about fifteen pages fit when conversations branch out.
- Module 21 is an ordinary sound mystery inside Ozma’s palace: a silent harp,
  a book room, a tail under a blue curtain, and a pink kitten rolling a golden
  ball. Trot, Captain Bill, and both birds return. Dorothy keeps the violet
  dress and uses a single brown ponytail tied with a blue ribbon. Save Glinda
  as a welcome option for a later story.

## Module 21 feedback and Module 22

- RJ understood the sound clues, the two birds' roles, and the distinction
  between `gumugulong` and `gumulong`. End questions were readily answerable.
  The brief VocDog review let her read three pages without stops; first-round
  success is evidence of reading readiness, not necessarily long-term recall.
- Current rhythm: about five minutes on the current module's earlier pages,
  under five on preview, six or seven on new pages and retelling, and the
  remaining twelve to fifteen on card review from a chosen earlier story.
  Keep the 12-page format; try one optional bonus page only if RJ asks for
  more and older-story review is not repeatedly squeezed out.
- RJ wants to keep Dorothy's ponytail. Module 22 revisits the palace music
  room with Polychrome, Tik-Tok, and Ozma. Dorothy tries the harp and meets
  her own pale pink kitten, distinct from Ozma's by a violet ribbon.
- The adult asked who does the action in `sinalubong sila ni Ozma`. Modules
  21 and 22 guides now distinguish the doer from the `ang`-group participant
  by using the verb pattern and markers together, not English word order.

## Module 22 feedback and Module 23

- RJ understood the harp sequence and the doer in the opening welcome.
  The quick vocabulary preview still works. Keep three-page batches
  optional and let the family resume from a one-sentence recap after gaps.
- Dorothy's violet-ribbon kitten is now Strawberry, named by RJ. Glinda
  has red-gold hair, blue eyes, and an unjeweled cream and rose-red gown.
  Her southern castle uses ivory marble and rose-red accents.
- Chapter 23 establishes that the Book records events as they happen;
  it is not a forecast. It reports Billina's basket of eggs rolling to
  the mouth of a cave. Ruggedo is only Dorothy's guess, not a culprit.
  A visit to Billina is the open thread for Module 24.

## Module 23 feedback and Module 24

RJ distinguished the record from the guess. After several days away, a
VocDog refresher and rereading the nine completed pages worked better than
assuming a recap would be enough. Allow that time. The family welcomes
original extensions of Oz. In Module 24, Billina counts all her eggs and
Strawberry reveals the blue stripe on Ruggedo’s own missing white stone.
Ruggedo (red cap, green coat, curly white beard) ends up with a kitten on
his lap. The basket mystery is resolved; no fixed sequel is required.

## Module 24 feedback and Module 25

RJ suspected the white object was not an egg at Billina’s count on page 5.
The uses of pa, the preview and rereading all worked; the last picture was
again the favorite. In Module 25 Ruggedo takes the group over the hill.
An echo repeats their calls until Billina answers from behind them with
different words. The picnic brings back the beard joke and isa pa.

Use ../TagaDog/Sources/cumulative_vocab.tsv alongside sample_vocab.tsv
for future calibration, including question wording. The family maintains
the file; keep it private and read-only. Repeated items can be reminders;
preserve phrases and distinct inflections. Neither list establishes mastery.
Four optional two-column preview files are in offline/module-25-vocdog/.

## Module 25 feedback and Module 26

Playing the echo was fun. Both readers found alingawngaw hard to say.
The kitten’s glances took some figuring out; isa pa was clear. The six
end questions went quickly. Random card play exposed questions that
assumed an earlier draw. Guides 24–25 have been revised. Module 26 keeps
the story level steady but tests a mild stretch on later suits.

RJ wanted the striped stone explained and suggested Tik-Tok and Ojo.
In this original extension, Ojo painted their river on the stone as a
keepsake. The two friends used to float leaves with yellow flowers as
passengers. Ojo wears a blue beret and tunic and has short black curls.
Ruggedo and Ojo meet again upstream. Keep both vocabulary references;
the family’s list now includes Module 25. Module 26 previews are local
in offline/module-26-vocdog/.

## Private textbook-guide experiment

The first textbook comparison is complete and remains private. The user placed
photographs of the two-page Grade 3 story *Ang Nawawalang Tupa* under
`../TagaDog/Sources/nawawalang tupa story/`. The folder contains `page1.jpg`,
`page2.jpg`, and the completed `study-guide.md`; it is Dropbox-backed but
intentionally untracked and is not part of the public MediaDog site.

The guide uses the original 415-row TSV plus all Filipino story and question
material in Modules 0–13—14 modules counting Module 0—as the prior-exposure
baseline. It carefully calls this “previously encountered,” not “mastered.” A
programmatic surface-form comparison supplies candidates, followed by manual
review of morphology, word families, idioms, and contextual meanings.

The resulting private guide contains:

- 35 rows of genuinely new roots, concepts, idioms, or meanings;
- 14 rows of new forms or meanings from familiar word families;
- a faithful transcription aligned with eight short English translation chunks;
- adult notes on reduplicative patterns, `ipinapastol`/`ipinastol`, and
  `tupa`/`kawan`;
- a warning that the final religious explanation is substantially more abstract
  than the visible narrative; and
- restrained notes on the printed `Kailangan mahanap ko ito` and `nahanap rin
  kita`, without asking RJ to interrupt the story to correct her textbook.

This is a successful reusable workflow for future textbook selections: retain
private source images in TagaDog, compare against the cumulative exposure corpus,
separate new concepts from familiar-family forms, translate in short aligned
chunks, and keep publication opt-in rather than automatic.

## Private Makabansa exam-prep pack

- Source folder: `../TagaDog/Sources/Makabansa exam prep 20261022/`
- Assigned content: ten photographed Aralin 5 spreads/pages covering textbook
  pages 86–105, *Ang Ugnayan ng Kapaligiran at Kultura sa Aking Komunidad*.
- Format reference: three photographs of a prior Grade 2 Makabansa exam. Use it
  only as evidence for familiar formats—spelling, true/false, matching, and
  selected response—not as evidence of Grade 3 scope or difficulty.
- Private outputs: `README.md`, `parent-study-guide.md`, `practice-test.md`, and
  `answer-key.md`; do not publish them through MediaDog unless explicitly asked.
- The pack organizes the lesson around environment → livelihood → product/food →
  festival/culture; includes English summaries, bilingual regional reference
  tables, vocabulary, oral prompts, an October 18–21 plan, and a 40-item Filipino
  practice test with separate explanatory key.
- The textbook is internally inconsistent about Leyte coastal barangays: the
  narrative says 138 and a later exercise says 255. Preserve the discrepancy in
  adult notes and emphasize the intended inference—coastal environment supports
  fishing and marine products—rather than requiring either disputed number.

## Creative continuity

The stories take place in L. Frank Baum's literary Oz world and currently reuse
Dorothy, Toto, Tik-Tok, and a small yellow bird with a red hat. Princess Ozma
joined them in Module 5, Polychrome in Module 6, Professor Wogglebug in Module 8,
Tin Woodman in Module 12, and Button-Bright in Module 13, with original
recurring designs recorded above. A tiny red bird in a yellow floppy hat and
Ozma's fluffy pink kitten join in Module 18.
Stories and images are original and avoid film-specific likenesses. Each guide
includes a production note to that effect.

The visual style is lush, warm, detailed watercolor and colored pencil on
textured paper in 3:2 landscape format. Later modules use approved earlier art as
identity/style references during generation. Final web assets are resized to
1200×800 JPEG, generally around 350–550 KB per image.

The illustrations are not decorative extras: they must clearly communicate plot,
actions, spatial relationships, emotional tone, and the meaning of new words.

## Collaboration tone and expectations

The user welcomes initiative and wants the project continued when calibration
evidence supports it. Give concise progress updates during material work. Explain
pedagogical choices concretely. Inspect generated images rather than accepting
them blindly. When a complete module is requested or clearly authorized, finish,
verify, commit, push, and validate the live deployment rather than stopping at a
draft.
