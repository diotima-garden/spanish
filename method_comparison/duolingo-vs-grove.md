# Duolingo vs. this grove's approach

**Date:** 2026-11-19
**Question:** How does Duolingo compare with this grove's whole approach in efficiency and methods, judged by explicit evaluation categories? The approach is the Anki deck with reading and transcript intake, extensive reading, ChatGPT voice practice, and a weekly conversation-only teacher. The goal is conversational Rioplatense fluency.

**Inputs:**
- Four parallel web-research streams: Duolingo's method, Duolingo's efficacy, input research, and research on spaced repetition, grammar and conversation.
- The Español deck's full review log, read via AnkiConnect on 2026-11-19.
- The learner's stated weekly time budget.
- The raw research notes are in `./research/`, one file per stream. Each section has Takeaway, Findings, Inferences and Gaps, with [verified]/[recalled] markers; reuse them on a re-run. The privacy rule was respected: no transcript or gap-ledger content appears here.

**Re-run trigger:** redo the scorecard once the outcome benchmark (recommendation 3) has two data points, or after any change to the weekly mix.

---

## Verdict

The self-built approach is better designed for conversation than Duolingo. That is not the same as proven better, because neither side has an outcome measure.

**Detail.** For a learner whose goal is conversational fluency in *Rioplatense* Spanish, the self-built system wins clearly: **73 vs 53 of 110 weighted points** on the scorecard below, and it still wins when the two unequally measured rows or the dialect row are removed. It wins on the things conversation depends on. It has 3.3 hours a week of free spoken interaction, while Duolingo's core path is mostly recognition and constrained production. It uses a retention engine with measured **94.1% mature retention**, against Duolingo's undocumented review scheduling. And it is strictly Rioplatense, while there is no evidence that Duolingo teaches voseo. Duolingo's advantages are real but sit in categories that matter less for this goal: graded input control, low friction, and engagement engineering. The caveat is just as important as the verdict. **Neither side has a trustworthy outcome measure for this goal.** Duolingo's outcome data is almost entirely company-funded, survivor-biased and silent on conversational speaking. The learner has only process proxies: Anki logs and moving down to an easier text after abandoning a too-hard one. So "wins" means "is better designed for the goal, on the evidence available." It does not mean "has been shown to produce more fluency per hour." The framework also exposes five gaps in the learner's setup. There is no native Rioplatense listening input. The fluency-development strand is effectively zero. Reading volume is low. The ChatGPT partner mostly recasts, and how the teacher handles errors is unknown. And there is no outcome benchmark.

## Eleven categories, anchored on Nation's four strands

Nation's Four Strands framework holds that a balanced program gives roughly equal time to four strands: **meaning-focused input (MFI)**, **meaning-focused output (MFO)**, **language-focused learning (LFL)** and **fluency development (FD)** ([Nation 2007 record](https://openaccess.wgtn.ac.nz/articles/journal_contribution/The_four_strands/12552167); [Newton 2024](https://jfs.ulis.vnu.edu.vn/index.php/fs/article/download/5201/4525)). Flashcards are explicitly LFL. Input counts as MFI only when about **95% of the language is already familiar**. FD requires *familiar* language used under pressure to go faster. The 25/25/25/25 ratio is expert guidance and has never been tested against other splits, so this report uses it as a diagnostic lens, not a target. The eleven scoring categories sit on top of it:

| Category | What it asks |
|---|---|
| Skill coverage (speaking/listening weighted) | How much practice of the skills conversation uses, in the form conversation uses them |
| Retention mechanism | Does learned material stay retrievable, and is the scheduler calibrated? |
| Input quality & i+1 control | Is the input comprehensible (~95% known), authentic and plentiful? |
| Output & feedback quality | Free versus constrained production, and whether errors get noticed and repaired |
| Personalization | Does content target *this* learner's gaps? |
| Dialect fit | Voseo, Argentine lexicon, sheísmo/zheísmo, Rioplatense intonation |
| Time efficiency | Progress toward the goal per hour (*unequally measured*) |
| Motivation & adherence | Does the learner keep showing up, and is the activity worth showing up for? |
| Ceiling | How far the method can carry a learner before it stalls |
| Observability | Can progress *toward the goal* be seen? (*unequally measured*) |
| Cost & friction | Money, setup and maintenance effort |

## The scorecard: a 20-point margin that survives sensitivity checks

Scores run 1–5. Weights reflect conversational fluency: ×3 for the categories closest to speaking and listening, ×2 for strong enablers, ×1 for the rest. Tags are defined in the legend at the end.

| Category | Wt | Duolingo | Learner | Evidence basis (confidence) |
|---|---|---|---|---|
| Skill coverage | ×3 | **2**: core exercises are tap, match and translate. 2026 "spoken tokens" let learners *speak the given answer* ([Q1 2026 letter](https://www.sec.gov/Archives/edgar/data/1562088/000162828026029790/q1fy26duolingo3-31x26share.htm)) [COMPANY]. Video Call turns are short ([StoryLearning](https://storylearning.com/duolingo-max-review)) [ANECDOTE] | **3**: 200 min/week of free conversation [LOG]. But all listening comes from interlocutors who adjust to the learner, with no native media | Med |
| Retention mechanism | ×2 | **2**: the only peer-reviewed scheduler is HLR (2016), whose reported win was +12% *engagement* ([Settles & Meeder](https://aclanthology.org/P16-1174.pdf)) [COMPANY]. HLR does worse than a constant baseline on Anki data ([srs-benchmark](https://github.com/open-spaced-repetition/srs-benchmark)) [EXPERT]. Current path scheduling is undocumented | **4**: FSRS with production retrieval. 90.0% pass rate, 94.1% mature [LOG]. Spacing and retrieval rest on STRONG evidence ([Cepeda 2008](https://pubmed.ncbi.nlm.nih.gov/19076480/); [Karpicke & Roediger](https://doi.org/10.1126/science.1152408)). Docked for default parameters and overuse of Hard [inference] | High |
| Input quality & i+1 | ×3 | **3**: Birdbrain tunes difficulty per exercise ([IEEE Spectrum](https://spectrum.ieee.org/duolingo)) [COMPANY]. But the audio is mostly synthetic TTS in a neutral register ([DuoRadio scaling](https://blog.duolingo.com/scaling-duoradio/)) [COMPANY], and volume is about 10 min/day | **2**: authentic Rioplatense text, but only 60 min/week. One book was abandoned at ~50% word comprehension [LOG], far below the 95% MFI threshold. Zero native listening | Med |
| Output & feedback | ×3 | **2**: production is constrained. Video Call gives no in-conversation feedback "for pedagogical reasons" ([wwwhatsnew](https://wwwhatsnew.com/2026/11/06/aprender-idiomas-ia-chatgpt-voz-duolingo-video-call-limites)) [COMPANY via press]. Explain My Answer is free but sometimes wrong ([Nibble](https://nibble-app.com/blog/is-duolingo-max-worth-it)) [ANECDOTE] | **3**: plenty of free output. The teacher does no explicit grammar work. How they handle errors is not recorded, and if it is mostly recasts, most of the feedback benefit is lost. The LLM recasts. This is partly offset by gap-harvesting into production cards [LOG + inference] | Med |
| Personalization | ×1 | **3**: personalization is exercise selection within a shared curriculum, optimized for "challenged but engaged" ([IEEE Spectrum](https://spectrum.ieee.org/duolingo)) [COMPANY] | **5**: every card comes from the learner's own reading or conversation gaps and is approved by the learner [LOG] | High |
| Dialect fit | ×2 | **1**: Mexican-leaning standard, with voseo described only as a dialect feature ([Duolingo dialects](https://blog.duolingo.com/spanish-dialects/); [DuolingoGuides](https://duolingoguides.com/what-type-of-spanish-does-duolingo-teach/)) [COMPANY/ANECDOTE] | **4**: deck and reading are strictly Rioplatense, with Spain forms purged [LOG]. Docked because ChatGPT voice defaults to a generic accent [inference] | High |
| Time efficiency ⚠ | ×2 | **2**: median **227 h** to finish old Unit 7 (Spanish), giving Intermediate High reading and Intermediate Low listening, with speaking unmeasured. Hours correlated *negatively* with outcomes ([DRR-21-03](https://duolingo-papers.s3.amazonaws.com/reports/Duolingo_whitepaper_language_read_listen_2021.pdf)) [COMPANY] | **3**: activities are dense (21.6 s per review, 1:1 talk). Reading above level wastes time. No outcome data [LOG + inference] | **Low** |
| Motivation & adherence | ×2 | **4**: streaks, leagues and experiments push DAU/MAU to ≈42%, computed from the figures in the [Q3 2026 letter](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm) [COMPANY]. Risk of a "streak plateau" ([UX case study](https://jiwonvyoo.github.io/portfolio/case/duolingo/duo.html)) [ANECDOTE] | **4**: studied on 91% of 267 days and every day of the last 29 [LOG]. Anki minutes per month have roughly halved since spring, and this is n = 1 | Med |
| Ceiling | ×2 | **2**: B2 content added in 2026 at AI speed and unaudited ([advanced content](https://blog.duolingo.com/courses-teach-advanced-content/)) [COMPANY]. Users report an intermediate plateau ([Clozemaster](https://www.clozemaster.com/blog/?p=7705)) [ANECDOTE] | **5**: no content ceiling. Authentic texts and a human tutor scale to C-levels [inference] | Med |
| Observability ⚠ | ×1 | **3**: population outcome studies exist but are company-funded ([DRR-21-03](https://duolingo-papers.s3.amazonaws.com/reports/Duolingo_whitepaper_language_read_listen_2021.pdf)). There is a per-learner Duolingo Score ([Duolingo Score](https://blog.duolingo.com/duolingo-score/)) [COMPANY]. Item intervals are invisible [inference] | **2**: rich process telemetry (the full review log) but **no outcome measure** [LOG] | Med |
| Cost & friction | ×1 | **4**: zero setup and a free tier, though Energy caps free volume ([Energy](https://blog.duolingo.com/duolingo-energy/)). Super price not verified | **2**: weekly tutor, an LLM subscription, curation and triage effort. Prices unknown [inference] | Low |
| **Weighted total (max 110)** | | **53 (48%)** | **73 (66%)** | |

⚠ = unequally measured. Duolingo has outcome data, but it is company-funded. The learner has only proxies.

**Sensitivity.** Dropping the two ⚠ rows gives **46 vs 65** (max 95). Dropping dialect fit, which a skeptic would call the thumb on the scale, gives **51 vs 65** (max 100). Dropping all three gives **44 vs 57** (max 85). The learner wins under every cut. The margin rests on skill coverage, retention, output and ceiling, not on the Rioplatense premium.

Duolingo's evidence is weak in a specific, checkable way. **Almost every quantitative Duolingo outcome study is written or funded by Duolingo.** The headline "four university semesters" result tested about **195 of 8,367** Spanish course completers, a sample that was highly educated and incentivized with certificates ([Taylor 2022](https://callej.org/index.php/journal/article/download/419/347/1013)). That study measured only reading and listening, and had no pretest or control group. The best speaking data comes from Pearson Versant, an automated test of short, largely scripted tasks: **66% of Spanish learners reached A2+** after Unit 5 ([Duolingo blog](https://blog.duolingo.com/how-well-does-duolingo-teach-speaking-skills)) [COMPANY]. The most rigorous pre/post study, also Duolingo-funded, found an oral gain of **d ≈ 0.29 over six months**. Minutes of use showed essentially no correlation with oral gains (r = .01), and "the majority of our learners remained at the beginning level" ([Sudina & Plonsky 2024](https://sla.sjtu.edu.cn/download/jsls.00021.plo.pdf)) [COMPANY]. The best comparison study, also Duolingo-funded, found 27–63 hours of Duolingo-only use roughly equal to one first-semester classroom term on beginner French measures, with 44–70% attrition across arms ([Kim et al. 2026](https://www.cambridge.org/core/product/68C0E7E296669798089C84CDC7F3BB9E/core-reader)) [COMPANY]. The only independent Duolingo-specific outcome study tested nine learners of Turkish ([Loewen et al. 2019](https://www.cambridge.org/core/journals/recall/article/abs/mobileassisted-language-learning-a-duolingo-case-study/A4D7C8F71782A37D258C19F357DDBCBE)). No source anywhere gives Duolingo hours to conversational (B1+) speaking.

The learner's side is weaker in a different way: it has **no outcome data at all**. Cumulative time is about **150–200 hours** [inference]. Only Anki's 51.3 h is measured. Reading started in May, and the conversation start dates are not logged. That is somewhat below the median a Duolingo survivor spent to reach half-B1 *receptive* skills. Whether the learner is ahead or behind that point is unknowable from current data. Closing that hole is recommendation 3.

## Four strands: zero fluency development and almost no native listening

The learner's ≈340 minutes per week split as follows under these assumptions:

- **Conversation:** 45% of tutor and ChatGPT time counts as MFO (learner speaking), 45% as MFI (listening to the partner), and 10% as LFL ("¿cómo se dice…?" and explanations).
- **Reading:** Mafalda now counts as 75% MFI and 25% LFL (lookups and choosing sentences for cards).
- **Anki:** 100% LFL.
- **FD:** none of the four FD conditions is deliberately met, since nothing involves repeating familiar material under time pressure, so FD is set to ~0.

Duolingo's column is entirely inference, because no strand breakdown is published. Translation and matching drills count as LFL. Spoken tokens are *constrained* production, so they also count as LFL, not MFO. Stories, DuoRadio and listening items count as MFI. Timed review of familiar items counts as FD.

| Strand | Learner min/wk (share) | Plausible range | Typical Duolingo user, 70 min/wk ([Apptopia](https://apptopia.com/en/insights/ai-threat-to-duolingo-overstated/)) | Nation balance for 340 min |
|---|---|---|---|---|
| MFI | 135 (40%) | 110–180 | ~12 (17%), synthetic and graded | 85 |
| MFO | 90 (26%) | 60–150 | ~3 (4%), more with daily Video Call | 85 |
| LFL | 115 (34%) | 100–130 | ~50 (71%) | 85 |
| FD | **0 (0%)** | 0–15 | ~5 (7%) | 85 |

Two findings hold under any defensible split.

**Fluency development is missing.** FD is the strand Newton calls "often neglected" and says "needs to be a larger part of the learning experience" ([Newton 2024](https://jfs.ulis.vnu.edu.vn/index.php/fs/article/download/5201/4525)). Unscripted conversation full of not-yet-learned language does not qualify.

**All 135 minutes of MFI come from the learner's own partners or from print.** None of it is unadjusted native speech. Duolingo is worse in absolute volume, at about a tenth of the learner's input, and in authenticity. But a typical Duolingo user's week is overwhelmingly language-focused drilling. The learner's week is closer to Nation's balance than Duolingo's on every strand except FD, where both are near zero.

## Duolingo leads on input control and friction, but loses on conversation

**Where Duolingo is stronger.** It controls i+1 automatically. Birdbrain predicts the probability of a correct answer and picks exercises to keep learners "challenged but engaged" ([IEEE Spectrum](https://spectrum.ieee.org/duolingo)). The learner had to discover the comprehension threshold by trial: one text was abandoned at about 50% comprehension, then the learner stepped down to Mafalda. That self-correction is a sign of working i+1 control, but it is slow and costs weeks. Duolingo is also nearly frictionless: no card authoring, no triage, no scheduling decisions. Its engagement machinery is industrial in scale, with hundreds of experiments on streaks and notifications ([Q3 2026 letter](https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm)). And it at least has population benchmarks, however compromised.

**Where the learner's approach is stronger.** It is stronger on almost everything conversation depends on. Production-direction practice builds productive knowledge and also produces substantial receptive knowledge. The reverse transfer is weaker ([UWE review of Webb 2009, Griffin & Harley 1996](https://uwe-repository.worktribe.com/OutputFile/869191)) [STRONG]. So a production-only deck is the right design for speaking. Interaction has a large, durable effect on development ([Mackey & Goo 2007](https://eprints.lancs.ac.uk/id/eprint/59863/)) [STRONG, book chapter]. Dialogue-based systems for speaking show **g = 0.61** ([Hou & Min 2025](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/31847710516602398819C5E594038E7B/S0958344025100268a.pdf/dialogue-based-computer-assisted-language-learning-systems-for-second-language-speaking-development-a-three-level-meta-analysis.pdf)) [STRONG]. That evidence comes mostly from EFL and pre-voice-mode systems, so applying it to ChatGPT voice is extrapolation. The May 2026 deck audit, which removed redundant cloze cards, leeches without a real-world anchor and Spain-register vocabulary, is quality control that Duolingo's own CEO deprioritized. He wrote that the company would "rather... take occasional small hits on quality than move slowly" ([Tom's Guide](https://www.tomsguide.com/ai/duolingo-wants-to-ditch-contractors-in-favor-of-ai)). Course units then tripled to 20,500 per quarter ([Q1 2026 letter](https://www.sec.gov/Archives/edgar/data/1562088/000162828026029790/q1fy26duolingo3-31x26share.htm)).

The grove's harvesting rule turns the LLM's recasts into later self-generated retrieval. The research supports the direction of that argument. In Lyster & Ranta's classroom data, recasts were the most common feedback move but produced the least learner uptake and repair. Elicitation produced the most ([Lyster & Ranta 1997](https://doi.org/10.1017/S0272263197001034)) [STRONG]. Prompts beat recasts across 15 classroom studies ([Lyster & Saito 2010](https://doi.org/10.1017/S0272263109990520)) [STRONG]. The grove's specific ≈0% versus ≈43% repair figures belong to the grove's own note and depend on how repair is counted. The step from in-conversation elicitation to *delayed* elicitation on a card is an untested analogy [inference].

**Gaps the framework exposes.**

**1. No native Rioplatense listening.** Reading-only learners perform poorly on listening tests ([Chang & Millett 2014, via TESL Ontario](https://contact.teslontario.org/develop-listening-fluency/)) [STRONG]. Familiarity with a dialect predicts comprehension of it ([Schoonmaker-Gates 2018](https://www.degruyterbrill.com/document/doi/10.1515/shll-2018-0007/pdf)) [STRONG]. Learners processed Buenos Aires Spanish differently from Mexican Spanish ([Benjamins chapter](https://benjamins.com/catalog/ihll.31.09she)). Listening also needs fewer words than reading: about **2,000–3,000 word families for 95% coverage** of informal speech ([van Zeeland & Schmitt replication](https://www.cambridge.org/core/journals/language-teaching/article/how-much-vocabulary-is-needed-to-use-english-replication-of-van-zeeland-schmitt-2012-nation-2006-and-cobb-2007/1D217A56A2E0056E67802A6A8360FDDE)), compared with about 4,000–5,000 for written text ([Laufer & Ravenhorst-Kalovski 2010](https://nflrc.hawaii.edu/rfl/item/206)). Argentine audio is therefore reachable sooner than Quiroga was.

**2. FD is effectively zero.** See the strands table above.

**3. Reading volume is low.** One graded reader yields "very little" retained vocabulary ([Waring & Takaki 2003](https://nflrc.hawaii.edu/rfl/item/78)) [STRONG]. Durable meaning knowledge needs roughly 8–10+ encounters ([Pellicer-Sánchez & Schmitt 2010](https://nflrc.hawaii.edu/rfl/item/207)). Sixty minutes a week of authentic text spread across authors cannot supply that many repetitions. The deck will not close the gap either. At the current **8.4 new cards a week (~440 a year)** [LOG], it patches gaps rather than building vocabulary. Its 474 "estimated vocabulary" counts *cards*, not word families, so it cannot be compared with coverage thresholds.

**4. The accuracy cost of a no-grammar tutor.** Explicit instruction outperforms implicit instruction for adult grammar: about d = 1.13 versus 0.54 ([Norris & Ortega 2000](https://doi.org/10.1111/0023-8333.00136)) [STRONG]. The newest synthesis finds only a minor gap ([Kang, Sok & Han 2019](https://www.switchboardta.org/evidence/thirty-five-years-of-isla-on-form-focused-instruction-a-meta-analysis/)). Corrective feedback has a medium, durable effect of about d = 0.61 ([Li 2010](https://doi.org/10.1111/j.1467-9922.2010.00561.x)) [STRONG]. The likely cost is in accuracy more than fluency: low-salience morphology such as the subjunctive, ser/estar and clitics stabilizes uncorrected [inference]. The tutor's two hours are the largest block in the week, with no explicit grammar focus. How much corrective feedback those hours contain is **unknown**: the learner hasn't said how the teacher handles mistakes. That determines how big this gap is.

**5. No outcome benchmark.** See the scorecard section.

**Anki calibration.** FSRS is on. The review log's factor field holds values from 100 to 1,097. Under SM-2 the minimum ease is 130%, so that field can't drop below 1,300; values this low are FSRS difficulty. *Inference:* the parameter arrays are empty, which means the parameters were never optimized. The overall pass rate of 90.0% matches the 0.9 target exactly. That average hides a split: mature cards pass at **94.1%**, above target, while young cards pass at 89.0% all-time and 87.2% in the last 29 days, below it. Together with difficulty values clustered near the maximum, this suggests the default parameters are miscalibrated by card maturity. Mature cards are likely being over-reviewed, and young cards may be under-scheduled. The 25.6% Hard rate on correct recalls likely pushes difficulty up further. Running the optimizer is a one-click fix ([Anki manual, FSRS](https://docs.ankiweb.net/deck-options.html#fsrs)). The expected result is longer mature intervals and possibly shorter young ones, not a guaranteed cut in total reviews.

## Five moves close the gaps for about two extra hours a week, much of it in dead time

| # | Action | Cost (min/wk) | Fixes | Evidence |
|---|---|---|---|---|
| 1 | **Add Rioplatense listening.** Argentine series, children's or animated shows, or podcasts at ≥90–95% comprehension, preferably during commutes and chores. Mine 0–1 card per session | **+90–120**, much of it in dead time | No native input, dialect exposure | Chang & Millett; Schoonmaker-Gates; [Webb & Rodgers 2009 via Frontiers](https://www.frontiersin.org/articles/10.3389/fpsyg.2022.831684) (TV vocabulary demands are lowest for children's shows) [STRONG] |
| 2 | **Restructure conversation time, adding nothing.** (a) Ask the tutor for *prompts* (elicitation or clarification requests, not recasts) on 2–3 target structures during the last 20 min. (b) Turn one ChatGPT session a week into a 4/3/2 retell: tell the same story in 4, then 3, then 2 minutes | **0** (reallocated) | Feedback cost, FD = 0 | Lyster & Saito 2010; Li 2010 [STRONG]; Newton 2024 [EXPERT] |
| 3 | **Install an outcome benchmark.** Each quarter, record a 3-minute monologue on a fixed prompt and track words per minute, pauses and self-repairs. Add a coverage check: count unknown words on one reading page. Once a year, take an external speaking test: Versant (used in Duolingo's speaking study) or ACTFL OPIc (used in independent app research) | ~15 per quarter, plus a test fee | Observability | [inference]; instruments from the [Duolingo speaking study](https://blog.duolingo.com/how-well-does-duolingo-teach-speaking-skills) and [Loewen et al. 2020 (Babbel), via ScienceDaily](https://www.sciencedaily.com/releases/2020/06/200609095027.htm) |
| 4 | **Tune Anki.** Run the FSRS optimizer, press Good on correct recalls (reserve Hard for genuine struggles), and say answers aloud | **roughly neutral to −15** [inference] | Miscalibrated intervals, encoding strength | [srs-benchmark](https://github.com/open-spaced-repetition/srs-benchmark) [EXPERT]; production effect, [MacLeod et al. 2010](https://doi.org/10.1037/a0018785) [EXPERT]; Hard effect [inference] |
| 5 | **Add one easy-reading session** at ≥95% known words (more Mafalda, comics, simple contemporary Argentine prose) before climbing the Martí→Cortázar ladder | **+30** | Reading volume, repetition | [Newton 2024](https://jfs.ulis.vnu.edu.vn/index.php/fs/article/download/5201/4525); [Jeon & Day 2016](https://scholarspace.manoa.hawaii.edu/items/b52a5591-ec04-4026-816f-434361a4e899) (adult extensive-reading effect largest) [STRONG] |

**Is any Duolingo element worth borrowing?** The app itself is not. Its core path drills a dialect the learner is actively purging, mostly through recognition, and its listening is synthetic. Two of its *design principles* are worth borrowing.

**Mastery checkpoints.** Duolingo's 2026 unit-end mastery checks ([Q1 2026 letter](https://www.sec.gov/Archives/edgar/data/1562088/000162828026029790/q1fy26duolingo3-31x26share.htm)) are the idea behind recommendation 3. Progress should be gated on a check, not assumed.

**Automatic difficulty control.** Before committing time to a text, the learner should apply a quick comprehension test, such as 95% known words on a sample page. That replaces discovering a text is too hard after weeks inside it.

Video Call's "no feedback during the call, transcript afterwards" model is already what the learner's triage does, with better downstream use.

## Conclusion

The comparison changes once the outcome studies are read closely. Duolingo's well-known numbers are *receptive* benchmarks of a self-selected few, and its own funded research shows oral gains unrelated to minutes spent. Its efficiency advantage is unproven for this goal, not just for this learner. The self-built system wins on design, but design is not outcome. The learner's real exposure is not Duolingo. It is the combination of zero native listening, zero fluency work and zero measurement. Together these mean the system could be producing a fluent-sounding but inaccurate speaker who struggles with real Buenos Aires speech, and no current metric would show it.

The highest-leverage change is therefore not adding a method but **closing the measurement loop**. With a quarterly speaking sample and a reading-coverage check, this setup would stop being an n = 1 belief and become something the grove can tune: harvesting caps, conversation format and reading level could all be adjusted against observed change. That is more than Duolingo publishes about any individual learner.

## Sources and evidence legend

**Tags.**
- **STRONG**: peer-reviewed and independent of the vendor being judged.
- **COMPANY**: written, funded or published by Duolingo, including peer-reviewed papers and shareholder letters.
- **EXPERT**: frameworks, open benchmarks, institutional or practitioner guidance.
- **ANECDOTE**: reviews, blogs, forums and press commentary.
- **LOG**: measured learner data (Anki review log via AnkiConnect, 2026-11-19, and the learner's own records). Accurate, but n = 1 and process-only.
- **inference**: the author's reasoning from the above.

Numbers marked "about" come from standard citations whose exact figures were not re-verified this session.

**Duolingo efficacy and product.**
- Taylor 2022, CALL-EJ: https://callej.org/index.php/journal/article/download/419/347/1013
- DRR-21-03: https://duolingo-papers.s3.amazonaws.com/reports/Duolingo_whitepaper_language_read_listen_2021.pdf
- Sudina & Plonsky 2024: https://sla.sjtu.edu.cn/download/jsls.00021.plo.pdf
- Kim et al. 2026, SSLA: https://www.cambridge.org/core/product/68C0E7E296669798089C84CDC7F3BB9E/core-reader
- Duolingo speaking study: https://blog.duolingo.com/how-well-does-duolingo-teach-speaking-skills
- Loewen et al. 2019: https://www.cambridge.org/core/journals/recall/article/abs/mobileassisted-language-learning-a-duolingo-case-study/A4D7C8F71782A37D258C19F357DDBCBE
- Krashen letter: https://mail.sdkrashen.com/content/articles/research_on_duolingo.pdf
- Duolingo Score: https://blog.duolingo.com/duolingo-score/
- Loewen et al. 2020 (Babbel), via ScienceDaily: https://www.sciencedaily.com/releases/2020/06/200609095027.htm
- Settles & Meeder 2016: https://aclanthology.org/P16-1174.pdf
- IEEE Spectrum, Birdbrain: https://spectrum.ieee.org/duolingo
- Q1 2026 letter: https://www.sec.gov/Archives/edgar/data/1562088/000162828026029790/q1fy26duolingo3-31x26share.htm
- Q3 2026 letter: https://www.sec.gov/Archives/edgar/data/0001562088/000162828026069474/q3fy26duolingo9-30x26share.htm
- Spanish dialects: https://blog.duolingo.com/spanish-dialects/
- Advanced content: https://blog.duolingo.com/courses-teach-advanced-content/
- DuoRadio: https://blog.duolingo.com/scaling-duoradio/
- Energy: https://blog.duolingo.com/duolingo-energy/
- AI-first memo: https://www.tomsguide.com/ai/duolingo-wants-to-ditch-contractors-in-favor-of-ai
- Apptopia: https://apptopia.com/en/insights/ai-threat-to-duolingo-overstated/

**SLA and learning science.**
- Nation 2007: https://openaccess.wgtn.ac.nz/articles/journal_contribution/The_four_strands/12552167
- Newton 2024: https://jfs.ulis.vnu.edu.vn/index.php/fs/article/download/5201/4525
- Cepeda 2008: https://pubmed.ncbi.nlm.nih.gov/19076480/
- Karpicke & Roediger 2008: https://doi.org/10.1126/science.1152408
- srs-benchmark: https://github.com/open-spaced-repetition/srs-benchmark
- Anki FSRS manual: https://docs.ankiweb.net/deck-options.html#fsrs
- UWE review of productive versus receptive learning: https://uwe-repository.worktribe.com/OutputFile/869191
- Norris & Ortega 2000: https://doi.org/10.1111/0023-8333.00136
- Kang, Sok & Han 2019: https://www.switchboardta.org/evidence/thirty-five-years-of-isla-on-form-focused-instruction-a-meta-analysis/
- Li 2010: https://doi.org/10.1111/j.1467-9922.2010.00561.x
- Lyster & Ranta 1997: https://doi.org/10.1017/S0272263197001034
- Lyster & Saito 2010: https://doi.org/10.1017/S0272263109990520
- Mackey & Goo 2007: https://eprints.lancs.ac.uk/id/eprint/59863/
- Hou & Min 2025: https://www.cambridge.org/core/services/aop-cambridge-core/content/view/31847710516602398819C5E594038E7B/S0958344025100268a.pdf/dialogue-based-computer-assisted-language-learning-systems-for-second-language-speaking-development-a-three-level-meta-analysis.pdf
- Laufer & Ravenhorst-Kalovski 2010: https://nflrc.hawaii.edu/rfl/item/206
- Waring & Takaki 2003: https://nflrc.hawaii.edu/rfl/item/78
- Pellicer-Sánchez & Schmitt 2010: https://nflrc.hawaii.edu/rfl/item/207
- Jeon & Day 2016: https://scholarspace.manoa.hawaii.edu/items/b52a5591-ec04-4026-816f-434361a4e899
- van Zeeland & Schmitt replication: https://www.cambridge.org/core/journals/language-teaching/article/how-much-vocabulary-is-needed-to-use-english-replication-of-van-zeeland-schmitt-2012-nation-2006-and-cobb-2007/1D217A56A2E0056E67802A6A8360FDDE
- Webb & Rodgers, via Frontiers: https://www.frontiersin.org/articles/10.3389/fpsyg.2022.831684
- Chang & Millett 2014: https://contact.teslontario.org/develop-listening-fluency/
- Schoonmaker-Gates 2018: https://www.degruyterbrill.com/document/doi/10.1515/shll-2018-0007/pdf
- Buenos Aires processing chapter: https://benjamins.com/catalog/ihll.31.09she
- MacLeod et al. 2010: https://doi.org/10.1037/a0018785

**Spot-checked against primary PDFs on 2026-11-19:**
- Sudina & Plonsky 2024: the d = .29 oral and d = .36 written gains, the r = .01 correlation between minutes and gains, the "majority remained at the beginning level" statement, and the Duolingo Efficacy Study grant.
- Taylor 2022: the 8,367 → 813 → 499 → 195 funnel, and the 90% degree-holder figure.

## Related

- `../parents/language/intake-channels.md`: the recast-to-elicitation argument that the grove's transcript triage rests on. This note scores it under *Output & feedback*.
- `../parents/language/production_vs_comprehension.md`: why the deck is production-only. It is backed here by the productive-versus-receptive transfer evidence.
- `../deck_quality_bootstrapping/`: the May 2026 deck audit cited under *Retention* and *Personalization*.
- `../reading-log/`: the reading progression used as the only reading-level proxy.
