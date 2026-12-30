# Project decisions

Last updated: 2026-12-30

## Module 26 calibration

A card selects one question independently. Name the person, place or object
inside the question when another card would otherwise supply it. Keep quick
entry questions; raise the challenge with sequence, comparison and evidence
on later suits, not with harder story prose. Check question-only words too.

## Module 22 calibration

Keep 12 pages and three new pages as the ordinary session size. The family
already has time for successful new reading and enjoyable recall. If RJ
repeatedly asks to keep going, try an optional fourth page before changing
the module length, sentence density, or difficulty.

Reuse the palace music room and show only one harp comparison: a long string
gives a lower note than a short one on this harp. Keep actor-marker
explanations in the adult guides and use a familiar verb in the story.

## Module 21 calibration

After the knot story’s higher vocabulary load and ambiguous procedural art,
return to an ordinary adventure with visible, separately checkable clues.
If an essential procedure cannot be shown accurately, use a verified diagram
or physical demonstration rather than treating generated art as instruction.
Keep flexible one-to-three-page reading, optional review first, and short
VocDog previews with phrases whenever useful.

This is a lightweight decision log. Preserve these decisions until new reader
evidence or an explicit user request justifies changing them.

## D-001 — Static publishing architecture

**Decision:** Publish plain HTML/CSS under `MediaDog/filipino/` on GitHub Pages.

**Why:** It is reliable, has no build step, fits the existing MediaDog repository,
and remains compatible with the older Android tablet used by the family.

## D-002 — Separate child reader and adult guide

**Decision:** Every module has a Filipino-only child reader plus a separate adult
guide with translation, vocabulary, grammar, suggested sessions, and answers.

**Why:** The story remains immersive and uncluttered while the adult has enough
support to verify meaning and guide discussion. The user explicitly reported that
the Module 0 guide was exactly what was needed.

## D-003 — Repetition is a feature

**Decision:** Use 12 pages over four days: three new pages per day, with all prior
pages reread before the new pages.

**Why:** This is the routine the family actually used successfully. Repeated
frames support prediction, fluency, vocabulary transfer, and morphology without
turning the story into drill.

## D-004 — Hold the calibrated level steady

**Decision:** Default new modules to about 250–265 running Filipino words, short
sentences, seven narrative illustrations, around 10–15 genuinely new words, and a
clear problem/sequence/solution structure.

**Why:** Module 0 was reported as exactly right in difficulty, length, complexity,
setting, and subject. A successful module does not by itself prove that a harder
module would be better.

## D-005 — Teach grammar through context first

**Decision:** Introduce related inflected forms naturally in the story and let
plot, pictures, and repetition establish their meaning. Explain them explicitly
only in the adult guide.

**Why:** RJ inferred Module 0 verb forms correctly from context and recognized
families such as `hanap` and `tulong`. The user considers this indirect grammar
learning a central success of the design.

## D-006 — Comprehension may be demonstrated flexibly

**Decision:** Accept Filipino, English, pointing, retelling from pictures, echo
reading, reading together, and alternating lines. Correct only what prevents
understanding.

**Why:** The objective is comprehension and enjoyment, not performance anxiety.
RJ already answers in both languages and sometimes provides the better
pronunciation model.

## D-007 — Illustrations carry instructional meaning

**Decision:** Create seven original 3:2 landscape illustrations per module in a
consistent watercolor-and-colored-pencil style. Each must depict a decisive story
beat and make new action or spatial vocabulary inferable.

**Why:** RJ especially loved the illustrations and sustained attention throughout
the story. The pictures successfully carry unfamiliar morphology and plot meaning.

## D-008 — Recurring Oz cast, original treatment

**Decision:** Continue using the literary Oz characters when appropriate, with the
established original designs and a production note; avoid film-specific likenesses.

**Why:** Recurring characters reduce cognitive load, provide emotional continuity,
and were well received. The original treatment keeps the project visually
coherent and distinct from film adaptations.

## D-009 — Vocabulary TSV is a reference, not a ceiling

**Decision:** Use `TagaDog/Sources/sample_vocab.tsv` to anchor familiar vocabulary,
but allow essential function words, derived forms, and inflections not present as
exact headwords. Document the important ones in the adult guide.

**Why:** Natural Filipino cannot be written using only isolated headwords, and
contextual recognition of related forms is one of the project's explicit goals.
The TSV's unlabeled marker column remains uninterpreted because its meaning is not
documented.

## D-010 — Add causal comprehension gradually

**Decision:** Module 1 adds two “why” questions while keeping the prose level and
overall question count stable. English answers remain fully valid.

**Why:** Module 0 literal comprehension was strong. Explaining why planting sites
were rejected is a small, meaningful extension that tests integrated understanding
without making decoding harder.

## D-011 — Optimize generated art before publishing

**Decision:** Keep working generations outside the repository and publish only
selected, inspected images resized to 1200×800 JPEG (currently quality 88).

**Why:** This preserves visual quality while keeping module downloads practical on
an older tablet and a potentially limited connection.

## D-012 — Add adult-only pronunciation support

**Decision:** Adult guides may mark stress on a short set of important story words
and briefly explain the four KWF pronunciation patterns. Keep those diacritics out
of the child story unless normal spelling requires them, and continue to prefer a
fluent speaker's recording as the model for natural rhythm.

**Why:** The adult reader reported occasional uncertainty about stress while RJ,
who hears Filipino at school, has a good ear and sometimes corrects pronunciation.
Filipino spelling does not provide a fully reliable Spanish-style stress rule;
targeted adult support solves the practical problem without cluttering RJ's text.

## D-013 — Reuse causal reasoning in new domains

**Decision:** Module 2 transfers the successful compare-and-choose structure from
planting to cooperative bridge building, including a final safety test.

**Why:** RJ found the planting choices logical and the “why” questions satisfying.
Changing the domain while preserving the reasoning load tests transfer without
raising the decoding level.

## D-014 — Rotate rather than accumulate video choices

**Decision:** Keep exactly 25 selections on the active root shelf and archive each
retired catalog under `videos/edition-NN/`.

**Why:** The project exists to replace an infinite recommendation feed with a
finite set. An ever-growing active archive would recreate the choice problem.

## D-015 — Permit a narrow melodic vocal-music category

**Decision:** Include a small number of carefully reviewed Filipino, school,
folk, choral, traditional, hymn, or educational performances when the words are
age-appropriate and the musical value lies chiefly in melody, harmony, and
singing together.

**Why:** RJ enjoys and performs this music, and Filipino songs add meaningful
language exposure. The exception does not authorize general commercial music
browsing or recommendation trails.

## D-016 — Treat the first Roblox shelf as a play-test bench

**Decision:** Begin with 10–12 exact promising experiences, all labeled for an
adult-child first visit. Promote an experience to the family's approved list only
after checking its current social systems, monetization, maturity, controls,
stopping points, and actual play loop.

**Why:** Roblox experiences are live services and can change independently of the
catalog page. Honest curation requires current gameplay, not just page research.

## D-017 — Use Roblox through finite entry points

**Decision:** Return to the catalog to choose another experience rather than using
search or recommendations. Keep communication off, spending at zero, and prefer
single-player or private-server play with natural 10–25 minute stopping points.

**Why:** This preserves the successful Media Shelf solution while accommodating
Roblox's social, commercial, and endlessly browsable design.

## D-018 — Separate typing instruction from game practice

**Decision:** Teach home-row position, assigned fingers, and accuracy with a
structured tutor. Use falling-letter, timed, or Roblox typing games only as short
practice after technique is introduced. Never use Roblox chat as practice.

**Why:** Speed games can motivate repetition but can also reinforce hunt-and-peck.
Open chat adds social pressure and unnecessary exposure without sound instruction.

## D-019 — Start Roblox creation tiny and explainable

**Decision:** Begin on the Windows 11 laptop with a private one-room Studio project
and one scripted behavior. AI may explain or help change one small element at a
time, but RJ and the adult must be able to explain retained code.

**Why:** At age eight, environment design and iterative testing are accessible.
A tiny finished game builds agency better than an opaque generated project.

## D-020 — Retain pronunciation aids and fluent recordings

**Decision:** Continue the short adult-only stress key in each guide and expand it
when a story introduces several potentially uncertain words. Treat recordings by
a fluent Filipino speaker as the preferred model for connected rhythm and stress.

**Why:** The Module 2 key helped, and the nephew's recordings were especially
useful. The adult correctly observed that final stress is substantially more
common than a Spanish-derived spelling rule would predict.

## D-021 — Transfer the pattern into a sound-and-music story

**Decision:** Module 3 moves from physical construction to listening and melody
while preserving the calibrated length, vocabulary load, causal reasoning, and
four-day reading routine.

**Why:** Three modules at the same level have produced strong comprehension,
morphological transfer, and enjoyment. A new sensory domain adds richness without
mistaking success for evidence that decoding difficulty should increase.

## D-022 — Make spatial relationships immediately legible in art

**Decision:** When an illustration depicts construction or another ordered
physical process, require the position and support role of each important part to
be evident at first glance.

**Why:** RJ thoughtfully noticed an apparent ambiguity in Module 2's branch
orientation. The resulting discussion was useful, but instructional art should
not depend on repairing an unintended spatial reading.

## D-023 — Treat 50 unfamiliar surface forms as a ceiling

**Decision:** Track the adult's conservative unfamiliar-word count alongside the
project's word-family estimate. Do not exceed Module 3's roughly 50 unfamiliar
surface forms; prefer a lower count while keeping stories natural.

**Why:** Module 3 remained manageable and enjoyable, but its vocabulary felt
noticeably denser. Different counting methods answer different questions: word
families estimate conceptual load, while the adult's form-by-form count better
captures what may look new on the page.

## D-024 — Welcome morphology hypotheses without hardening them into rules

**Decision:** Continue giving RJ contextual contrasts such as
`gagawa`/`gumawa` and `lilipad`/`lumipad`. Acknowledge her observation about
`-um-` and reduplication, but keep the fuller aspect explanation in the adult
guide and avoid presenting either clue as a universal tense rule.

**Why:** Her observation is strong evidence that contextual grammar learning is
working. Filipino verb forms depend on aspect, affixes, focus, and context, so an
early useful pattern should remain a revisable hypothesis.

## D-025 — Use a kite story to tighten novelty while preserving reasoning

**Decision:** Module 4 reuses familiar building, location, weather, waiting, and
safety language around one small kite-specific vocabulary cluster.

**Why:** The story can lower surface novelty without becoming repetitive. Its
tree, river, and hill choices sustain the causal reasoning RJ consistently enjoys,
and the kite's movement makes paired verb forms visually concrete.

## D-026 — Target roughly 30 unfamiliar surface forms for now

**Decision:** Use Module 4's adult-observed count of about 30 unfamiliar forms as
the working target for Module 5, while retaining the broader 50-form ceiling.

**Why:** Module 4 felt a little easier than Module 3 but remained interesting,
clear, and highly enjoyable. This is better evidence than raising the load merely
because RJ successfully managed the denser story.

## D-027 — Separate comprehension from spontaneous Filipino production

**Decision:** Continue accepting full English explanations and short Filipino
phrases as strong evidence of comprehension. The adult may naturally recast a
correct phrase as one complete Filipino sentence once, without requiring
repetition or turning the story into oral drill.

**Why:** RJ can explain complex causal reasoning in English and produce meaningful
Filipino phrases, while full spontaneous sentences are still emerging. Modeling
can expose useful syntax without misclassifying an expressive-language stage as a
reading failure.

## D-028 — Introduce Ozma as an active collaborator

**Decision:** Princess Ozma enters in Module 5 with an original literary-inspired
design and a substantive problem-solving role. Preserve her established dark
wavy hair, emerald circlet, emerald-and-ivory dress, gold-leaf embroidery, and
green slippers in any future appearance.

**Why:** RJ explicitly requested Ozma. Making her define, test, and repair the
solution gives the requested princess genuine agency and keeps her integrated
with the story's reasoning rather than using her as decoration.

## D-029 — Depict every named illustrated action literally

**Decision:** If prose adjacent to an illustration says that a character claps,
sings, dances, points, pulls, or performs another visible action, the final image
must unmistakably show that exact action.

**Why:** RJ noticed that Module 4's page-10 image did not literally show the bird
clapping or Tik-Tok dancing. Her close reading is valuable evidence that general
emotional agreement is not enough when pictures carry instructional meaning.

## D-030 — Supply exact short answers instead of improvised recasts

**Decision:** Beginning with Module 6, pair every discussion question with a
reliable two-to-five-word Filipino answer and, where useful, one short complete
sentence. The adult may offer or read these verbatim but need not generate a new
recast from RJ's spontaneous language.

**Why:** Module 5's examples helped, but neither available adult can reliably
produce elementary Filipino recasts on demand. Correct stored models preserve
the benefit without asking the adult reader to guess at unfamiliar morphology.

## D-031 — Refine morphology hypotheses around the actual base

**Decision:** Affirm RJ's recognition that `darating` and `dumating` concern
arrival, while identifying `dating` as their shared base. Do not teach the letter
sequence `ating` as a general signal because it also occurs in unrelated words.

**Why:** Contextual pattern finding is working exactly as intended. A small,
adult-guide-only refinement keeps a productive hypothesis flexible and accurate.

## D-032 — Introduce Polychrome through observable rainbow conditions

**Decision:** Polychrome enters Module 6 as an active guide in a compare-and-test
story about sunlight, fine airborne water, and viewing position. The rainbow is a
real optical result within Oz rather than an unexplained spell.

**Why:** RJ requested the Daughter of the Rainbow. A visible light-and-water
problem gives her knowledge and agency, supports causal retelling, and adds a
small accurate science idea without raising the reading level.

## D-033 — Do not require impossible animal actions for group prose

**Decision:** When a group action would be awkward for one member of the cast,
name the characters who perform it. In Module 6, Dorothy and Tik-Tok clap while
the bird watches rather than requiring the bird to clap magically.

**Why:** RJ reasonably questioned how the bird could clap. Oz may be magical, but
instructional text and art are clearer when ordinary physical actions remain
internally coherent.

## D-034 — Turn answer support into a self-checking evidence path

**Decision:** Beginning with Module 7, pair every short Filipino answer with its
exact story page and a neutral either/or prompt. If an answer differs in meaning,
the adult rereads that page, offers the printed choice, reads the short answer
once, and moves on without improvising a grammar explanation.

**Why:** The Module 6 short-answer bank was very useful, but the non-Filipino-
speaking adult still needs a reliable way to respond when an answer differs.
Returning to visible evidence supports comprehension while removing the need to
diagnose grammar or invent a correction.

## D-035 — Let Polychrome remain and connect the story to RJ's art

**Decision:** Polychrome stays with the group in Module 7 and leads a practical
paint-mixing story prompted by RJ's own colored drawing of her. Dorothy, Tik-Tok,
and Polychrome each make or use a color, and the finished picture becomes a gift
for Ozma.

**Why:** RJ loved Polychrome, drew her, and noticed that she had not left. Carrying
that relationship forward honors close reading and turns the child's creative
response into the next story problem rather than treating the requested
character as a one-module cameo.

## D-036 — Hold lexical novelty below a successful upper count

**Decision:** Treat the adult's roughly 38 unfamiliar Module 6 forms as a
manageable upper observation, not a new target. Module 7 deliberately uses 27
unique surface forms absent from the TSV headword column and Modules 0–6 while
preserving the established 260-word scale.

**Why:** Comprehension and enjoyment remained strong, but there is no reader
evidence that a higher vocabulary load would improve learning. Repeated causal
frames and familiar morphology remain more valuable than continual escalation.

## D-037 — Supply three page questions for every story page

**Decision:** Beginning with Module 8, each adult guide supplies three natural,
carefully checked Filipino questions and exact model answers for each of the 12
pages. The adult normally chooses one after a page and rotates among the others
on later rereadings; they are options, not a 36-item quiz.

**Why:** The family has developed a productive read-one-page, discuss-one-page
routine. RJ often answers in simple Filipino, but the adult cannot reliably
improvise grammatical Filipino questions. A printed bank permits frequent oral
interaction without exposing either reader to guessed constructions.

## D-038 — Use harmless art variation for critical reading

**Decision:** Continue to require illustrations to preserve facts essential to
the plot, causal sequence, safety, and embedded science. Do not require exact
continuity in every secondary count or decorative detail when a discrepancy can
prompt a productive comparison between prose and picture. Guides may invite the
neutral question, “Does the picture say exactly the same thing as the words?”

**Why:** RJ noticed changing bowl, jar, and painting details in Module 7. The user
explicitly values this as practice in critical reading and does not want harmless
differences treated automatically as defects. Misleading instructional evidence
remains unacceptable; secondary variation can be useful.

## D-039 — Continue embedding real knowledge inside fantasy plots

**Decision:** Favor small, observable ideas from science, art, engineering,
nature, or other real knowledge when they create the story problem and solution
without raising the language level. Keep the knowledge accurate, visible, and
subordinate to character and adventure.

**Why:** The rainbow conditions and paint mixing increased interest and causal
reasoning while strengthening rather than interrupting language learning. The
family strongly endorses this direction.

## D-040 — Introduce Professor Wogglebug through magnetic testing

**Decision:** Module 8 introduces Professor Wogglebug as a brightly dressed,
four-handed insect scholar who helps find a lost iron key. Wood, stone, an iron
spoon, and Tik-Tok's copper hand establish that magnets attract certain metals,
not every metal.

**Why:** RJ requested the character, and Tik-Tok's established copper body makes
the common misconception “all metal sticks to magnets” into a memorable story
test. The professor earns his place by guiding evidence rather than merely
delivering a lecture.

## D-041 — Expand to four optional questions per page

**Decision:** Beginning with Module 9, provide four natural Filipino questions
and exact model answers for each story page. The adult chooses one at a time and
rotates among them on later readings.

**Why:** Module 8's three questions per page were highly useful and increased
Filipino answers. The user requested one more choice for variety, not a larger
quiz burden.

## D-042 — Preserve meaning checks while gradually lengthening the span

**Decision:** Continue accepting an English paraphrase after a Filipino line as
strong evidence that the words produced a mental scene. On familiar pages only,
occasionally read two or three lines or a whole page before the paraphrase, and
sometimes use pointing, acting, prediction, or retelling instead.

**Why:** The family's alternating line-and-meaning routine directly guards
against pronunciation without comprehension. Gradually delaying the check builds
sustained comprehension without removing a method that is working.

## D-043 — Return Wogglebug through a sound-and-vibration experiment

**Decision:** Module 9 compares a loose string, a taut string touching a branch,
and a taut unobstructed string in a two-cup telephone. The visible causal sequence
teaches that the cup and string vibrate, while preserving the calibrated reading
level and Wogglebug's active experimental role.

**Why:** RJ understood and enjoyed Wogglebug's magnetic testing and anticipated
another experiment. A string telephone offers accurate, observable knowledge,
reuses familiar sound and `dikit` language, and supports another clear
test-revise-succeed plot.

## D-044 — Distinguish brushing contact from sticking

**Decision:** Use the `dikit` family for sticking, adhering, or close attachment,
as in a key sticking to a magnet. Use the `sayad` family when an object merely
brushes or touches against another object. Module 9 has been corrected from
`nakadikit`/`dumidikit` to `sumasayad`/`sumayad` for the string and branch.

**Why:** The user's semantic objection was accurate. Preserving this distinction
prevents a productive word-family inference from becoming an overgeneralization.

## D-045 — Protect the thirty-minute session ceiling

**Decision:** Prioritize the current module's three new pages and cumulative
reread. Rotate older stories as time and interest permit; a complete older-module
reread is useful but never mandatory. On familiar text, a meaning check may cover
two or three lines, followed by one targeted detail question if needed.

**Why:** RJ prefers the longer meaning span, and attention remains strong within
roughly thirty minutes. Vocabulary retention is better served by pleasant,
rotating rereading than by extending a session to complete a quota.

## D-046 — Continue Wogglebug with light and shadow

**Decision:** Module 10 uses a lantern, paper bird, and white cloth to establish
that an object between light and screen produces a shadow, and that bringing the
object closer to the lantern enlarges the shadow. Toto and Wogglebug turn the
test into a shadow play for Ozma.

**Why:** The plot fulfills the promised next experiment, embeds accurate visible
knowledge, supports paired motion and result forms, and ends in purposeful play
rather than a lecture.

## D-047 — Interpret the practical count as novelty plus retention

**Decision:** Continue recording the adult's practical unfamiliar-word count even
when it includes forms from earlier modules that are not yet securely learned.
Compare it with the programmatic first-appearance count rather than treating the
two numbers as contradictory.

**Why:** Module 10's practical count of 34 included older unsettled words. That is
useful retention evidence and remains within the successful band; it does not
justify increasing or sharply reducing the level by itself.

## D-048 — Use easy question families as a bridge

**Decision:** Preserve four varied questions per page, but ensure that each page
offers at least one accessible `sino`, `saan/nasaan`, count, choice, or concrete
`ano` question when the text permits. Let quick Filipino success precede an
optional causal or sequence question.

**Why:** RJ answers these concrete patterns immediately in Filipino and comes
close on harder questions. The ladder supports production without weakening the
reasoning that she already handles well in English.

## D-049 — Teach buoyancy through a clay-boat redesign

**Decision:** Module 11 keeps the amount of clay constant while changing its
shape from a solid ball to a broad hollow boat, then adds cargo until water enters
over the rim. A wider, higher-sided redesign carries a flower to Ozma.

**Why:** The sequence makes shape, displacement, load, waterline, overload, and
revision visible without requiring abstract terminology in the child story. It
also gives Toto another active, physically coherent role.

## D-050 — Tighten first appearances after a higher practical count

**Decision:** Keep the successful 12-page, roughly 260-word story scale, but hold
Module 12 to 23 programmatically new surface forms after Module 11 produced a
practical count of about 45, including older unsettled words.

**Why:** Full comprehension, transfer, rhythm, and enjoyment show that the format
remains right. The higher practical count is a reason to strengthen recurrence
and consolidation, not to disrupt a reading habit that has continued almost
daily since Module 0.

## D-051 — Distinguish static location from action-location questions

**Decision:** Continue using `sino` as the most reliable Filipino entry point and
offer static `nasaan` and concrete one-subject `ano` questions early. Retain
action-location, transitive, sequence, and cause questions as optional harder
steps rather than treating all question forms as equally easy.

**Why:** RJ readily answers who and simple position questions but is less certain
when a question requires her to hold an action, object, and location together.
That difference reflects sentence-production load, not failure to understand the
story's locations or events.

## D-052 — Return favorite characters through visible plant-water science

**Decision:** Module 12 brings back Polychrome and the yellow bird and introduces
Tin Woodman through a three-flower colored-water comparison. Equal clear, red,
and blue water, an initial unchanged observation, later stem streaks, and an
unchanged clear-water flower make the inference visible.

**Why:** RJ explicitly missed Polychrome and the bird and named Tin Woodman as a
character she likes. Water moving through flower stems supplies each character a
practical role, embeds accurate knowledge, rewards patient observation, and
supports `aakyat`/`umakyat`/`umaakyat` without raising the language level.

## D-053 — Count the Filipino question bank in lexical calibration

**Decision:** Continue reporting story-only first appearances, and also report how
many additional first-appearance surface forms occur in the 48 Filipino page
questions and model answers.

**Why:** The adult's practical Module 12 count of 35 explicitly included the page
questions because the family reads and discusses them. Story-only counts still
help control prose, but the combined package better represents RJ's actual
language exposure.

## D-054 — Integrate stress cues with vocabulary

**Decision:** Beginning with Module 13, combine the former pronunciation key and
vocabulary-and-patterns sections into one table. Write the Filipino entry with
the stressed syllable capitalized and keep the meaning and contextual note beside
it. Continue treating a fluent recording as the best model.

**Why:** The same important words were being duplicated in two sections. The
adult suggested the integrated format, which preserves every useful cue while
reducing lookup and repetition.

## D-055 — Use random-page cards after sequential learning

**Decision:** Endorse drawing cards numbered 1–12 to review an older familiar
module out of order, reading the selected page and answering one or two printed
page questions. Learn every new story in narrative order first, and allow a peek
at neighboring pages when context is genuinely missing.

**Why:** RJ finds the card method more enjoyable than another linear reread. It
requires retrieval of the page's mental scene without relying on the preceding
page, while the printed questions protect the non-Filipino-speaking adult from
having to improvise unfamiliar forms.

## D-056 — Introduce Button-Bright through map-and-compass navigation

**Decision:** Module 13 introduces Button-Bright at four similar garden paths. A
flat compass identifies north; Button-Bright aligns the map, identifies east,
leads the group, and checks again at a second fork before reaching the palace.

**Why:** RJ requested Button-Bright. Navigation provides a small accurate science
idea, clear spatial evidence, and an active role that fits his literary tendency
to get lost without making him helpless. The repeated check supports
`liliko`/`lumiko` and `umiikot`/`umikot` at the established level.

## D-057 — Keep textbook analyses private and compare by exposure

**Decision:** Store experimental textbook scans and family study guides under
`../TagaDog/Sources/` rather than publishing them automatically. Compare each
selection against the TSV and all previously completed Filipino story and
question material. Report genuinely new roots/concepts separately from new
forms or meanings of familiar families, and call the baseline “previously
encountered” rather than “known” or “mastered.”

**Why:** The private guide is useful without reproducing textbook material on the
public site. Exact-token subtraction alone misclassifies Filipino morphology,
while a two-stage programmatic and manual review gives the adult a practical
list without overstating RJ's retention.
## D-058 — Bridge school aspect labels through a visible event sequence

**Decision:** Module 14 uses `matutunaw`, `natutunaw`, and `natunaw` around one
visible melting event. The adult guide maps them to both the current DepEd terms
`kontemplatibo`, `imperpektibo`, and `perpektibo` and the textbook's traditional
`panghinaharap`, `pangkasalukuyan`, and `pangnagdaan`, while the child reader
remains a story rather than a terminology exercise.

**Why:** RJ's school work may create confusion if time labels are treated as
mechanical English tenses. A predicted, unfolding, and completed change supplies
a sound anchor without detaching morphology from meaning.

## D-059 — Essential visual evidence outranks amusing discrepancy

**Decision:** Continue allowing harmless illustration differences that invite
close reading, but do not let backgrounds reveal a solution or let art contradict
a necessary causal, spatial, or experimental condition.

**Why:** RJ correctly observed that a visible palace dissolved Button-Bright's
navigation problem. Her close reading is valuable; the premise must survive it.

## D-060 — Formalize the four-suit random review

**Decision:** Map hearts to question 1, diamonds to question 2, clubs to question
3, and spades to question 4. Ace through queen select pages 1–12; a king is a
wild choice.

**Why:** The game increases enjoyment, context retrieval, and Filipino production
while the printed question bank prevents unreliable adult improvisation.

## D-061 — Separate exam-content evidence from exam-format evidence

**Decision:** Use the assigned Grade 3 Aralin 5 pages as the authority for what RJ
must learn. Use the returned Grade 2 exam only to select familiar practice
formats such as spelling, true/false, matching, and multiple choice. Add causal
short answers because they are prominent in the Grade 3 lesson itself.

**Why:** The old exam is useful evidence about school conventions but cannot
reliably predict the scope, depth, or wording of an unreturned Grade 3 exam.
Separating those roles produces relevant practice without false precision.


## D-062 — Make story comprehension primary and translation selective

**Decision:** Beginning with Module 15, read a meaningful chunk without
line-by-line interruption. Use an English retell, pointing, or one printed
Filipino question as an occasional gist check. Translate an exact sentence only
when it is interesting, when a word blocks the plot, or when the reader's mental
picture differs from the text.

**Why:** Module 14 showed that intensive checking can consume half the session
without advancing the main reading goal. RJ already demonstrates comprehension
through detailed retelling, prediction, contextual morphology, and critical
comparison with art. More fluent, enjoyable reading now has greater expected
value than proving every line.

## D-063 — Treat questions, cards, and the four-day rhythm as optional supports

**Decision:** Keep four correct Filipino questions per page so the adult never
has to improvise, but label the bank as a menu rather than an assignment. The
card game is offered only while it feels playful. Three new pages and four days
remain useful defaults, not completion rules; the family may read four to six
pages when a story is flowing or pause for school demands.

**Why:** The supports solved real earlier problems, but a successful scaffold
should not become a source of testing pressure. Module 14's science questions
also showed that question difficulty can accidentally exceed both the story and
the reader's background knowledge.

## D-064 — Return Module 15 to a concrete narrative problem

**Decision:** Module 15 uses Polychrome's three windblown picture-book pages, a
three-location search, and a three-picture Toto-and-ball sequence. It contains no
science concept that must be explained before the story can be understood.

**Why:** Science plots have enriched vocabulary, but Module 14 crossed the point
where scientific reasoning and Filipino reading could be cleanly separated. A
plain narrative tests the revised meaning-first routine while preserving
sequencing, inference, familiar characters, and enjoyment.

## D-065 — Trust a successful gist retell

**Decision:** When RJ's retell after an uninterrupted three-page chunk preserves
the events and important details, do not require line-by-line translation.
Sample an exact line only to investigate a genuine ambiguity or mismatch.

**Why:** Her first Module 15 chunk produced a nearly exact translation without
prompting. Rechecking every line would consume reading time without producing
new evidence of comprehension.

## D-066 — Preserve the reader-chosen three-page and card rhythm

**Decision:** Use three new pages on each of four story sessions because RJ
actively chooses that amount, then allow nine to twelve older pages selected by
card value and one question selected by suit. Add an optional fifth session for
end questions, retelling, or favorite pages.

**Why:** The routine is now reader-owned gamification rather than an adult quota.
It produces attentive rereading, retrieval from partial context, and voluntary
Filipino answers while keeping sessions near thirty minutes.

## D-067 — Disclose AI assistance and keep an offline sharing copy

**Decision:** Clearly state that the family reading project was created with
OpenAI tools and human review. Maintain a complete ignored offline copy and ZIP
for noncommercial demonstration to RJ's teacher and a few parents. Include only
the public Filipino library, never private textbook photographs or study packs.

**Why:** Current OpenAI terms permit sharing subject to human review and honest
disclosure. An ignored copy avoids publishing duplicate files while allowing the
entire library to work on an Android tablet without internet access.

## D-068 — Use a concrete parade sequence for Module 16

**Decision:** Module 16 uses a small garden parade with a failed fast attempt, a
steady drumbeat, tangled ribbons, and a successful coordinated finish.

**Why:** The sequence provides visible action, reusable verb families, and
familiar characters without making background science a prerequisite for
reading comprehension.

## D-069 — Protect independent tablet reading from assessment

**Decision:** Treat RJ's voluntary use of the offline library as pleasure
reading. Do not require translation, questions, a retell, or a reading log after
an independent session.

**Why:** Choosing to read outside the regular shared session is unusually strong
evidence of intrinsic motivation. Turning it into another assessed activity
would risk weakening the very behavior the project is trying to cultivate.

## D-070 — Let voluntary volume rise without raising difficulty

**Decision:** Accept fifteen to twenty total pages in a thirty-minute shared
session when RJ chooses them, while keeping new-story difficulty and the
three-new-page opening stable.

**Why:** Increased rereading speed and stamina are evidence of fluency, not a
reason to raise lexical or grammatical difficulty. The card game is supporting
context retrieval across familiar stories.

## D-071 — Use a three-clue narrative for Module 17

**Decision:** Module 17 follows three envelopes through a fountain, two visually
distinct paths, a hollow tree, a harmless false tapping sound, and a workshop,
ending with a garden book cart.

**Why:** The story provides concrete sequencing and one child-accessible
inference without prerequisite science. The book-cart ending also affirms RJ's
new independent reading without instructing or testing her.

## D-072 — Prefer explicit agents in learner-facing questions

**Decision:** When a correct causative or object-focus construction would omit
or blur who gives an instruction and who performs it, prefer a slightly longer
question that names both roles. Module 17's `Ano ang ipinahanap ni Tin Woodman?`
is revised to `Ano ang sinabi ni Tin Woodman na dapat hanapin ng mga kaibigan?`

**Why:** The original question was grammatical, but RJ and the adult reasonably
read Tin Woodman as the searcher. At this stage a question should reveal story
comprehension rather than make the learner resolve an avoidable voice ambiguity.

## D-073 — Let RJ's library and character requests drive Module 18

**Decision:** Module 18 sorts story, mathematics, science, and cat books into
four picture-marked cart sections. A cat-covered counting book supplies the
single correction: inspect the contents rather than classify by the cover alone.
Introduce the requested red bird in a yellow floppy hat and Ozma's pink kitten as
active helpers.

**Why:** The plot honors RJ's direct editorial suggestions, gives both new
characters meaningful actions, and provides a concrete classification problem
without raising the reading level or requiring background science.

## D-074 — Use a tiny vocabulary preview to protect story flow

**Decision:** Permit a two-to-four-minute VocDog recognition preview before each
three-page group, normally no more than about ten genuinely new or rusty items.
Use multiword phrases when they carry the scene. Begin reading even if one item
remains uncertain, and treat removal from the cycle as “ready for this page,” not
“mastered.”

**Why:** The family's experiment reduces lookup interruptions while preserving
uninterrupted, meaning-first reading. It adds useful scaffolding without turning
the session into vocabulary memorization.

## D-075 — Introduce Scarecrow through the two birds' viewpoint

**Decision:** Module 19 introduces Scarecrow in a cornfield. The birds' ordinary
hesitation, his welcoming bow, a windblown invitation, a ribbon-only false clue,
and the birds' view from above create the complete story. The red bird remains the
yellow bird's companion, and Ozma receives a new dress without losing her stable
identity cues.

**Why:** The plot honors RJ's requested cast, adds one accessible real-world idea
about scarecrows and viewpoint, and keeps the language problem concrete after a
relatively high practical unfamiliar count in Module 18.

## D-076 — Keep learner questions inside the story's evidence and vocabulary

**Decision:** End questions should normally use words and distinctions already
present in the story or its brief preview. If a new abstract question term is
worth introducing, preview it deliberately. Revise Module 19's `nag-atubili`
and `sapat` questions to concrete story-language questions.

**Why:** Both original questions tested unfamiliar wording more than story
comprehension. `Nag-atubili` also weakened the story's explicit evidence that the
birds were afraid. Concrete wording lets RJ show what she understood in Filipino.

## D-077 — Preserve VocDog as a brief reader-owned preview

**Decision:** Continue the roughly ten-item, one-to-two-minute VocDog preview
before each new three-page group because RJ now requests it herself. Include old
but shaky items and use phrases only when the phrase supplies one useful picture.

**Why:** The preview reduces lookup interruptions, gives RJ an enjoyable quick
success, and supports uninterrupted reading without becoming vocabulary study.

## D-078 — Introduce Trot and Captain Bill through a bounded making story

**Decision:** Module 20 introduces Trot and Captain Bill at the original Lake of
Lilies. Dorothy and Trot bind a light picnic blanket with a square knot after the
first knot twists loose. The story states that the knot is not for tying or
lifting a person.

**Why:** The visible hand sequence suits the contextual reading method, honors
RJ's cast request, gives Dorothy the requested new dress, and adds useful practical
knowledge without requiring an abstract science explanation.
