# Evidence base: SRS flashcards, skipping explicit grammar, and conversation practice (human tutor + LLM voice) for an adult L2 Spanish learner

Learner profile being evaluated: Spanish since Feb 2026 (Rioplatense), goal conversational fluency. Anki deck of production-first EN→ES sentence cards mined from books and own speaking errors (~4 new/day, no recognition cards); 4×20 min/week ChatGPT voice; 2 h/week conversation-only tutor with explicitly NO grammar focus.

Tag legend: **STRONG EVIDENCE** = peer-reviewed empirical/meta-analytic; **EXPERT GUIDANCE** = practitioner/researcher opinion, open-source benchmark, manuals; **ANECDOTE** = forum/blog/user reports.
Verification legend: **[verified]** = number/claim seen in a fetched page or search result this session. **[recalled]** = standard figure from the literature that I could not re-open this session (paywalled); the citation/DOI is correct to my knowledge but the report writer should hedge exact decimals ("about").

---

## Q1. Spacing and retrieval practice (Cepeda 2006/2008, Karpicke & Roediger, Kim & Webb 2022)

### Takeaway
Spacing and retrieval practice are among the most robust findings in learning science, and they replicate specifically for L2 vocabulary (Kim & Webb 2022: 48 experiments, delayed-test advantage for spacing is medium-to-large). An Anki deck is a direct implementation of both; the evidence base for "using SRS at all" is strong, the remaining questions are about *what* goes on the cards.

### Cited Findings
- **STRONG EVIDENCE [recalled]** Cepeda, Pashler, Vul, Wixted & Rohrer (2006), *Psychological Bulletin* 132(3):354–380 — meta-analysis of 839 assessments of distributed practice from 317 experiments in 184 articles; spaced learning beat massed learning across retention intervals; the optimal inter-study gap grows with the retention interval. — [doi:10.1037/0033-2909.132.3.354](https://doi.org/10.1037/0033-2909.132.3.354)
- **STRONG EVIDENCE [verified]** Cepeda, Vul, Rohrer, Wixted & Pashler (2008), *Psychological Science* 19(11):1095–1102 ("temporal ridgeline"): at any test delay, increasing the gap first increases then gradually reduces final performance; the optimal gap increases as test delay increases. The optimal gap as a proportion of test delay *declines* as delay lengthens — roughly 20–40% of a 1-week test delay, falling to ~5–10% for a 1-year delay [the 1-year ratio is recalled; the in-press version cited ~20% at one year — secondary sources' "10–20%" rule of thumb is a paraphrase]. N ≈ 1,350 online participants [recalled]. — [PubMed 19076480](https://pubmed.ncbi.nlm.nih.gov/19076480/); [PDF](https://www.evullab.org/pdf/CepedaVulRohrerWixtedPashler-PS-2008.pdf)
- **STRONG EVIDENCE [recalled]** Karpicke & Roediger (2008), *Science* 319:966–968 — Swahili–English word pairs: repeated retrieval of already-learned items produced ~80% recall at one week vs ~35% when items were dropped from testing (but kept in study); repeated studying after learning added almost nothing. Learners' predictions of their own recall did not reflect this. — [doi:10.1126/science.1152408](https://doi.org/10.1126/science.1152408)
- **STRONG EVIDENCE [recalled]** Roediger & Karpicke (2006), *Psychological Science* — testing beat restudying on 1-week delayed recall (~61% vs ~40%), even though restudy was better at 5 minutes. — [doi:10.1111/j.1467-9280.2006.01693.x](https://doi.org/10.1111/j.1467-9280.2006.01693.x)
- **STRONG EVIDENCE [verified]** Kim & Webb (2022), "The Effects of Spaced Practice on Second Language Learning: A Meta-Analysis," *Language Learning* 72(1):269–319 — 98 effect sizes from 48 experiments (N = 3,411). Spaced practice has a medium-to-large effect on L2 learning. Shorter spacing matched longer spacing on immediate posttests but was *less* effective on delayed posttests; equal vs expanding spacing produced similar effects; moderators included learning target, number of sessions, retention interval. — [BL record](https://eld.bl.uk/catalog/100152978253_0x000001) (DOI not verified)
  - Secondary-source figures (not confirmed against the paper's tables): g = 0.58 immediate, g = 0.80 delayed vs massing. — [CALL-EJ citing paper](https://callej.org/index.php/journal/article/download/87/396)

### Inferences
- "Use SRS for L2 retention" is about as well supported as anything in applied cognitive psychology. Equal-vs-expanding being a wash (Kim & Webb) means the scheduler's exact shape matters less than *spacing at all* + *long enough gaps for the target retention interval*.
- Karpicke & Roediger's result implies the learner should not suspend/drop "learned" cards early; continued retrieval is what produces long-term retention.

### Gaps
- Exact Kim & Webb pooled g for spaced vs massed (immediate/delayed) not verified from the primary tables.
- Little L2-specific evidence on spacing for *sentence-length production* items (most studies use word pairs).

---

## Q2. FSRS vs SM-2 (and Duolingo HLR) — benchmark numbers; Anki 23.10

### Takeaway
On the open-spaced-repetition benchmark (~10k Anki collections, ~350M evaluated reviews), FSRS-6/7 predicts recall clearly better than FSRS v3 and Duolingo's half-life regression (HLR): log loss 0.340–0.346 vs 0.469 for HLR (lower is better). SM-2 itself is not in the current README table. "FSRS saves 20–30% of reviews vs SM-2 at equal retention" is an EXPERT GUIDANCE/simulation claim, not a peer-reviewed result, and some users report the opposite.

### Cited Findings
- **EXPERT GUIDANCE [verified]** srs-benchmark README (open-spaced-repetition, page © 2026). Dataset (no same-day reviews): 9,999 collections, 349,923,850 evaluated reviews. Results (mean ± 99% CI): — [github.com/open-spaced-repetition/srs-benchmark](https://github.com/open-spaced-repetition/srs-benchmark)
  | Algorithm | Log loss ↓ | RMSE(bins) ↓ | AUC ↑ |
  |---|---|---|---|
  | FSRS-7 | 0.3401 | 0.0634 | 0.7167 |
  | FSRS-6 | 0.3460 | 0.0653 | 0.7034 |
  | FSRS-4.5 | 0.3625 | 0.0764 | 0.6891 |
  | FSRS v3 | 0.4364 | 0.1097 | 0.6605 |
  | HLR (Duolingo) | 0.4694 | 0.1275 | 0.6369 |
  | AVG constant baseline | 0.3945 | 0.1034 | 0.4997 |
  | RWKV-Instant (neural, best) | 0.2773 | 0.0250 | 0.8329 |
  - Note: HLR's log loss (0.469) is *worse than a constant-average baseline* (0.395) on Anki data; with same-day reviews included, HLR log loss 0.705 vs FSRS-7 0.321. — same source
  - The README's dataset description is internally inconsistent (mentions both "20 thousand people / ~1.7B reviews" and "10 thousand users / ~727M reviews"). — same source
  - The README results tables contain no SM-2/Anki-default row (confirmed by a second targeted fetch); it links separate fsrs-vs-sm15 / fsrs-vs-sm17 repos for SuperMemo comparisons.
- **EXPERT GUIDANCE [verified]** Expertium's benchmark write-up (same 9,999 collections / 349,923,850 reviews): FSRS-6 (with recency weighting) has "99.6% superiority over Anki SM-2" — i.e., lower log loss than SM-2 for 99.6% of users. Caveat from the author: SM-2 "wasn't designed to predict probabilities," so an interval-to-probability converter was added; "There is no way to have a truly fair, no caveats, comparison between FSRS and SM-2." SM-2's numeric log loss/RMSE appear only as table images (not quotable). Timeline on same page: FSRS v3 Oct 2022, v4 Jul 2023, v4 integrated into Anki Nov 2023; FSRS-7 described as "the final version." — [expertium.github.io/Benchmark.html](https://expertium.github.io/Benchmark.html)
- **EXPERT GUIDANCE [verified via secondary]** FSRS default parameters are fit on ~727M reviews from ~10k users. — [dsebastien FSRS concept note](https://concepts.dsebastien.net/concept/fsrs/)
- **EXPERT GUIDANCE / ANECDOTE [verified, conflicting]** Claimed review savings vs SM-2 at equal retention range from 15–20% to 20–30% (simulation-based) up to 30–50% (commercial page); Anki forum users report FSRS sometimes schedules *more* reviews than SM-2 at 90% desired retention. — [mindomax](https://www.mindomax.com/fsrs-vs-sm2-spaced-repetition-algorithm); [dev.to](https://dev.to/palachdigital_20fd679f5fe/why-fsrs-is-better-than-sm-2-2m17); [Anki forum thread](https://forums.ankiweb.net/t/has-anyone-done-a-live-comparison-of-fsrs-and-sm2-as-implemented-in-anki-it-looks-like-no-so-can-anyone-help-me-set-it-up/34996/16)
- **EXPERT GUIDANCE [verified via secondary]** FSRS was integrated natively into Anki 23.10 (released late 2023) as an opt-in alternative to SM-2. — [Anki Wikipedia](https://en.wikipedia.org/wiki/Anki); release notes: [ankitects/anki 23.10](https://github.com/ankitects/anki/releases/tag/23.10); manual: [Anki manual – FSRS deck options](https://docs.ankiweb.net/deck-options.html#fsrs)
- **STRONG EVIDENCE [recalled]** Duolingo HLR: Settles & Meeder (2016), ACL — HLR reduced prediction error vs Leitner/Pimsleur baselines on Duolingo data and improved daily engagement ~12% in an A/B test [recalled]. — [doi:10.18653/v1/P16-1174](https://doi.org/10.18653/v1/P16-1174)

### Inferences
- For this learner, FSRS (Anki ≥23.10) is the right scheduler choice; the gain is mainly fewer wasted reviews / better-calibrated intervals, not better learning per review. With ~4 new cards/day, daily load is small under either scheduler (my estimate, unsourced), so the scheduler choice is second-order compared with card design.
- HLR doing worse than a constant baseline on Anki data is partly a domain-shift effect (it was designed for Duolingo's lesson-embedded practice), so "Duolingo's algorithm is worse" should be phrased as "worse at predicting Anki-style recall."

### Gaps
- No peer-reviewed paper comparing FSRS and SM-2 *learning outcomes* (only prediction metrics and simulations).
- No verified primary number for "reviews saved" at fixed retention — neither the srs-benchmark README nor expertium's benchmark page states one; all percentages found are secondary/simulation claims.

---

## Q3. Productive (L1→L2) vs receptive (L2→L1) retrieval; sentence cards vs isolated words; sentence mining

### Takeaway
Learning direction is largely transfer-appropriate: L1→L2 (productive) practice builds productive knowledge best, and also yields substantial receptive knowledge, whereas L2→L1 practice transfers poorly to production. A production-only deck is therefore well aligned with a speaking goal; the cost is time per card (productive retrieval is harder/slower) and possibly less receptive breadth. Evidence that sentence cards beat word cards is mixed — context helps use/transfer but can reduce number of items learned per minute; "sentence mining" itself is expert/community guidance.

### Cited Findings
- **STRONG EVIDENCE [verified via secondary]** Reviews summarize Griffin & Harley (1996), Mondria & Wiersma (2004), Webb (2009a,b), Waring (1997): productive learning tends to yield greater productive knowledge than receptive learning. — [UWE repository review](https://uwe-repository.worktribe.com/OutputFile/869191)
- **STRONG EVIDENCE [recalled]** Webb (2009), "The effects of receptive and productive learning of word pairs on vocabulary knowledge," *RELC Journal* 40(3):360–376 — Japanese EFL learners; receptive learning produced larger receptive gains, productive learning larger productive gains, and productive learning also produced sizable receptive knowledge (but not vice-versa to the same degree). — citation confirmed in [UWE review](https://uwe-repository.worktribe.com/OutputFile/869191) (DOI not verified; details recalled)
- **STRONG EVIDENCE [recalled + conflicting secondary reports]** Mondria & Wiersma (2004), in Bogaards & Laufer (eds.), pp. 79–100 — productive learning gave roughly as much receptive retention as receptive learning plus more productive knowledge, but cost more study time; combining receptive + productive did *not* raise receptive retention. One secondary source instead characterizes them as finding receptive learning more effective — the report should hedge. — [UWE review](https://uwe-repository.worktribe.com/OutputFile/869191); conflicting characterization in [Hadi Azimi paper](https://c4i2016.khu.ac.ir/ijal/files/site1/user_files_795657/eng/hadiazimi-A-10-1420-2-2a1e9a4.pdf)
- **STRONG EVIDENCE [recalled]** Griffin & Harley (1996), "List learning of second language vocabulary," *Applied Psycholinguistics* 17:443–460 — performance best when test direction matches learning direction; L1→L2 learning transferred to L2→L1 testing better than the reverse. — citation confirmed in [UWE review](https://uwe-repository.worktribe.com/OutputFile/869191) (DOI not verified; findings recalled)
- **STRONG EVIDENCE [recalled]** Steinel, Hulstijn & Steinel (2007), *SSLA* 29(3) — paired-associate learning of L2 idioms: best scores when learning direction matched test direction (receptive learning → receptive test; productive → productive). Directly relevant to idiom/chunk cards. — (bibliographic reference only; DOI not verified this session)
- **STRONG EVIDENCE [recalled]** Sentence vs. isolated words: Laufer & Shmueli (1997, *RELC Journal*) found words presented in isolation or minimal sentence context were retained better than in longer text contexts; Prince (1996, *Modern Language Journal*) found translation (word-pair) learning yields more items learned, while context learning gives better transfer to use, especially for stronger learners; Webb (2007, *Language Teaching Research* 11(1)) found a single glossed sentence added little over word pairs for most knowledge aspects. — bibliographic references only (DOIs not verified this session; findings recalled — treat as approximate and move to Gaps if the writer needs a hard source)
- **EXPERT GUIDANCE (community)** "Sentence mining" (i+1 sentences from native input, popularized by AJATT/Refold-style communities) is a practitioner method; I found no controlled study evaluating it as such. Tag any claims about its superiority as EXPERT GUIDANCE/ANECDOTE. — (no peer-reviewed source located; see Gaps)

### Inferences
- The learner's no-recognition design is consistent with the evidence *for a speaking goal*, because productive practice subsumes much receptive knowledge (Webb 2009; Mondria & Wiersma 2004). The main risk is that EN→ES sentence cards test recall of a whole sentence, which makes grading fuzzy (partial-credit sentences) and reviews slow; the active ingredient is the target chunk, so cards should keep one clear target per sentence (cloze-like production).
- Error-mined cards are a form of focus-on-form on the learner's own interlanguage (see Q4) — this partially compensates for the tutor's no-grammar rule.
- 4 new cards/day ≈ 1,460 items/year — low throughput vs typical vocabulary-size goals for conversational fluency (e.g., several thousand word families), so most vocabulary growth must come from input/conversation, not the deck. (Inference; vocabulary-size targets not researched in this note.)

### Gaps
- No study found on production-only SRS decks of whole sentences for adult L2 speaking fluency.
- No controlled evaluation of "sentence mining."
- Mondria & Wiersma's exact percentages not verified; secondary sources disagree on characterization.

---

## Q4. Cost of skipping explicit grammar instruction; corrective feedback

### Takeaway
Meta-analyses consistently find explicit instruction > implicit instruction for adult L2 grammar (Norris & Ortega 2000; Spada & Tomita 2010; Goo et al. 2015), though the most recent broad synthesis (Kang, Sok & Han 2019, g = 1.06 overall for form-focused instruction) found only a minor explicit-implicit difference, and meta-analyses favoring explicit instruction are partly an artifact of explicit-knowledge outcome measures. Corrective feedback reliably helps (Li 2010 medium effect, durable); prompts that push self-repair beat recasts in classrooms (Lyster & Saito 2010). A conversation-only, no-correction tutor likely forfeits most of this. The classic "cost" evidence is Canadian French immersion: fluent, comprehensible, but persistently inaccurate grammar after years of meaning-focused input.

### Cited Findings
- **STRONG EVIDENCE [recalled]** Norris & Ortega (2000), *Language Learning* 50(3):417–528 — 49 studies; L2 instruction overall large effect (d ≈ 0.96); explicit treatments d ≈ 1.13 vs implicit d ≈ 0.54; effects durable on delayed tests. — [doi:10.1111/0023-8333.00136](https://doi.org/10.1111/0023-8333.00136); described in [UTB catalogue record](https://vufind-test.katalog.k.utb.cz/SummonRecord/FETCH-LOGICAL-a5506-42d91e4f02957c96df2203a73511a6160850a7f06063a3e9c11b24dc8e8ca7173)
- **STRONG EVIDENCE [verified, qualitative]** Spada & Tomita (2010), *Language Learning* 60(2) — 41 studies; explicit instruction produced larger effects than implicit for both simple and complex grammatical features; effects held on free (spontaneous) production measures too [the latter recalled]. — [U Toronto summary](https://www.eas.utoronto.ca/node/790); [bohrium](https://www.bohrium.com/paper-details/interactions-between-type-of-instruction-and-type-of-language-feature-a-meta-analysis/811806560392052736-6763)
- **STRONG EVIDENCE [verified qualitative; numbers recalled]** Goo, Granena, Yilmaz & Novella (2015), in Rebuschat (ed.) *Implicit and Explicit Learning of Languages*, pp. 443–482 — 34 samples (11 from Norris & Ortega + 23 from 1999–2011); explicit instruction more effective overall (g ≈ 1.29 explicit vs g ≈ 0.77 implicit [recalled]). — [De Gruyter/Benjamins](https://www.degruyterbrill.com/document/doi/10.1075/sibil.48.18goo/html)
- **STRONG EVIDENCE [verified]** Kang, Sok & Han (2019), "Thirty-five years of ISLA on form-focused instruction: A meta-analysis," *Language Teaching Research* 23(4):428–453 — 54 studies, 5,051 learners (1980–2015); overall g = 1.06 (95% CI 0.84–1.29); only a *minor* difference between explicit and implicit instruction; significant moderators: outcome-measure mode, learners' onset L2 proficiency, setting, intensity. [Recalled: implicit instruction showed comparable or larger effects on delayed posttests.] — [Switchboard summary](https://www.switchboardta.org/evidence/thirty-five-years-of-isla-on-form-focused-instruction-a-meta-analysis/)
- **STRONG EVIDENCE [verified]** Critique: broad instruction-vs-no-instruction meta-analyses (including Kang et al.) can't tell which specific interventions work; caution in interpretation. — [SSLA commentary](https://www-cambridge-org.ezproxyberklee.flo.org/core/journals/studies-in-second-language-acquisition/article/call-for-cautious-interpretation-of-metaanalytic-reviews/76C39A1C16E34AEA928E69FF89F69E72)
- **STRONG EVIDENCE [verified]** Explicit interventions also produced larger effects for collocation learning (2021 meta-analysis, *IRAL*). — [IRAL 2021](https://www.degruyterbrill.com/document/doi/10.1515/iral-2021-0218/html)
- **STRONG EVIDENCE [verified qualitative; d recalled]** Li (2010), *Language Learning* 60(2):309–365 — 33 studies; corrective feedback has a medium overall effect (d ≈ 0.61 [recalled]) that was maintained over time; lab studies > classroom studies; [recalled] explicit feedback stronger short-term, implicit feedback relatively more durable on delayed tests. — [Cambridge (Lyster, Saito & Sato 2013 review citing Li)](https://resolve.cambridge.org/core/journals/studies-in-second-language-acquisition/article/oral-feedback-in-classroom-sla/4999EE1C8379B2BF026B148EAF373CA1); [doi:10.1111/j.1467-9922.2010.00561.x](https://doi.org/10.1111/j.1467-9922.2010.00561.x)
- **STRONG EVIDENCE [verified]** Lyster & Saito (2010), *SSLA* 32(2) — 15 classroom studies (N = 827): CF significant; medium effects for recasts, large for prompts; prompts significantly more effective than recasts in within-group contrasts; younger learners benefited more. — [Cambridge](https://www.cambridge.org/core/product/4999EE1C8379B2BF026B148EAF373CA1); [doi:10.1017/S0272263109990520](https://doi.org/10.1017/S0272263109990520)
- **STRONG EVIDENCE [recalled]** Lyster & Ranta (1997), *SSLA* 19(1):37–66 — French immersion classrooms: recasts were ~55% of teacher feedback moves but led to the least learner uptake (~31%) and lowest repair; elicitation led to uptake ~100% of the time and the highest rate of student-generated repair; metalinguistic clues and clarification requests also produced high uptake. — [doi:10.1017/S0272263197001034](https://doi.org/10.1017/S0272263197001034)
- **STRONG EVIDENCE [recalled]** Swain (1985), "Communicative competence: some roles of comprehensible input and comprehensible output in its development," in Gass & Madden (eds.), *Input in Second Language Acquisition*, Newbury House — Canadian French immersion students after years of meaning-focused input reached native-like comprehension but their productive grammar remained noticeably non-native; this motivated the Output Hypothesis. — bibliographic reference only (no URL verified)
- **EXPERT GUIDANCE [recalled]** Fossilization/stabilization (Selinker 1972; Han 2004, *Fossilization in Adult Second Language Acquisition*, Multilingual Matters) is a recognized phenomenon in adult SLA; Higgs & Clifford (1982, US government language schools) argued that early communication-only training without accuracy focus produced "terminal" learners — expert observation, not controlled evidence. — bibliographic references only (no URL verified)

### Inferences
- What skipping explicit grammar *likely* costs this adult: slower accuracy gains on low-salience, low-communicative-value morphology (Spanish subjunctive triggers, ser/estar, por/para, clitic placement, gender agreement, preterite/imperfect) that conversation tolerates; risk of stabilizing comprehensible-but-inaccurate output. The meta-analytic explicit-vs-implicit gap is roughly d ≈ 0.5 (Norris & Ortega; Goo) but shrinks in Kang et al. 2019 and is inflated by test type — so "large cost" is not certain; "measurable accuracy cost, smaller fluency cost" is a defensible summary.
- Error-mined Anki cards are effectively delayed explicit CF with retrieval practice — evidence-consistent and probably the highest-value element of the setup for accuracy.
- The biggest evidence-backed fix is not grammar lessons but asking the tutor for *some* corrective feedback — ideally prompts (elicitation/clarification requests) on a few target structures — which preserves a conversation focus while recovering the CF effect (Li 2010; Lyster & Saito 2010).

### Gaps
- Exact Spada & Tomita and Li (2010) delayed-test effect sizes not verified this session.
- No study isolates "adult learner using SRS + conversation, zero explicit grammar" vs. with grammar.

---

## Q5. Interaction hypothesis, output hypothesis, 1:1 tutoring value

### Takeaway
Interaction with negotiation of meaning and feedback has a reliable, durable positive effect on L2 development (Mackey & Goo 2007), and producing output pushes learners to notice gaps (Swain). 1:1 tutoring is the strongest general educational intervention, but Bloom's "2 sigma" overstates it: careful reviews put human tutoring nearer d ≈ 0.4–0.8.

### Cited Findings
- **EXPERT GUIDANCE / theory [recalled]** Long (1996), "The role of the linguistic environment in second language acquisition," in Ritchie & Bhatia (eds.), *Handbook of Second Language Acquisition*, Academic Press — Interaction Hypothesis: negotiation for meaning, especially with feedback, facilitates acquisition by connecting input, attention, and output. — bibliographic reference only (no URL verified)
- **STRONG EVIDENCE — caveat: book chapter, Lancaster eprints lists it "Refereed: No"; widely cited meta-analysis [verified citation; numbers recalled]** Mackey & Goo (2007), "Interaction research in SLA: A meta-analysis and research synthesis," in Mackey (ed.), *Conversational Interaction in SLA*, OUP, pp. 407–453 — ~28 studies; interaction had a large overall effect on immediate posttests (d ≈ 0.75) maintained on delayed tests; lexical effects large immediately, grammar effects grew from immediate to delayed tests [figures recalled; full text not accessible]. Note: book chapter, listed "not refereed" in Lancaster eprints. — [Lancaster eprints](https://eprints.lancs.ac.uk/id/eprint/59863/)
- **STRONG EVIDENCE [recalled]** Loewen & Sato (2018), state-of-the-art review in *Language Teaching* 51(3) — interaction research shows consistent benefits; feedback within interaction is a key active ingredient. — [doi:10.1017/S0261444818000125](https://doi.org/10.1017/S0261444818000125)
- **EXPERT GUIDANCE / theory** Swain's Output Hypothesis (1985, 1995): producing language forces syntactic processing, noticing of gaps, hypothesis testing; motivated by immersion learners' accuracy shortfalls. — see Swain (1985) link in Q4
- **STRONG EVIDENCE [recalled]** Bloom (1984), *Educational Researcher* 13(6) — tutored students ~2 SD above conventional-class students (mastery-learning studies, small samples). — [doi:10.3102/0013189X013006004](https://doi.org/10.3102/0013189X013006004)
- **STRONG EVIDENCE [recalled]** VanLehn (2011), *Educational Psychologist* 46(4) — human tutoring effect d ≈ 0.79, not 2.0; step-based ITS d ≈ 0.76. — [doi:10.1080/00461520.2011.611369](https://doi.org/10.1080/00461520.2011.611369)
- **STRONG EVIDENCE [recalled]** Nickow, Oreopoulos & Quan (2020), NBER WP 27476 — meta-analysis of 96 RCTs of K-12 tutoring: pooled effect ≈ 0.37 SD. — [NBER w27476](https://www.nber.org/papers/w27476)

### Inferences
- The tutor hours are well-founded *as interaction*; the "no grammar" restriction most hurts the feedback component that Mackey & Goo / Li identify as a key driver. Interaction without feedback reduces to practice + negotiation of meaning, which still helps fluency/comprehension.
- Bloom's 2-sigma is not about L2 conversation tutoring and should be quoted as an upper-bound anecdote of the tutoring literature.

### Gaps
- Almost no controlled studies of adult 1:1 online conversation tutoring (iTalki/Preply-style) on speaking outcomes; evidence is extrapolated from interaction and CF research.
- Mackey & Goo numbers not verified this session.

---

## Q6. LLM voice partners (ChatGPT voice / GPT-4o era, 2023–2026)

### Takeaway
Meta-analytic evidence on dialogue systems/chatbots for L2 speaking shows a moderate positive effect (g ≈ 0.61 in Hou & Min 2025, ReCALL), and studies consistently report reduced speaking anxiety and higher willingness to communicate. But most studies are small, short, quasi-experimental, EFL, and not specifically ChatGPT voice mode; I found no rigorous RCT of GPT-4o voice on fluency/accuracy. LLM feedback in conversation tends to be implicit (rephrasing/recasts) or absent unless prompted, and quality on context-sensitive/fossilized errors is weaker.

### Cited Findings
- **STRONG EVIDENCE [verified]** Hou & Min (2025), *ReCALL*, three-level meta-analysis of dialogue-based CALL for L2 speaking: 16 studies, 89 effect sizes, overall g = 0.61 (moderate). Significant moderators: type of system, meaning constraint, modality. Not significant: education stage, proficiency, setting, corrective feedback, intervention length, interaction type, measure. — [ReCALL PDF](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/31847710516602398819C5E594038E7B/S0958344025100268a.pdf/dialogue-based-computer-assisted-language-learning-systems-for-second-language-speaking-development-a-three-level-meta-analysis.pdf)
- **STRONG EVIDENCE [verified link; number recalled]** Bibauw, Van den Noortgate, François & Desmet (2022), "Dialogue systems for language learning: A meta-analysis," *Language Learning & Technology* 26(1) — pre-LLM dialogue systems; overall moderate effect (d ≈ 0.59 [recalled]). — [LLT](https://www.lltjournal.org/item-detail/1035)
- **EXPERT GUIDANCE [search-summary only; source paper unconfirmed]** A search summary reported a 2026 conference meta-analysis of conversational chatbots on L2 learning: 67 studies (2011–2025), 237 effect sizes, g = 0.61 (95% CI 0.48–0.74); delayed posttests g = 0.92 vs immediate g = 0.58. It was not established which paper these numbers come from; a possibly matching record is the UCLouvain "Hype or hope? A meta-analysis of conversational chatbots on L2 learning" (Bibauw/Desmet group). Do not rely on these numbers without confirmation. — [UCLouvain record (attribution unconfirmed)](https://research.dial.uclouvain.be/entities/publication/29791a54-111b-40eb-bacb-346494980619)
- **[search-summary only; source attribution and peer review unconfirmed]** A search summary reported another chatbot-speaking meta-analysis: 16 experimental studies (k = 17), overall g = 1.035 — small k, less stable; possibly the DergiPark PDF but not confirmed. — [DergiPark (attribution unconfirmed)](https://dergipark.org.tr/en/download/article-file/5297158)
- **STRONG EVIDENCE (peer-reviewed journal; small study) [title/venue verified]** Mixed-methods study (*Humanities & Social Sciences Communications*, 2025) on AI conversation bots: improved L2 speaking and reduced speaking anxiety. — [Nature HSSC s41599-025-05550-z](https://www.nature.com/articles/s41599-025-05550-z) (full text not accessible this session; design details unverified)
- **Peer review unverified (ResearchGate PDF) [search snippet only]** 2025 RCT, 30 adult learners, chatbot vs control in conversation classes: chatbot group higher speaking-proficiency gains and greater increases in willingness to communicate and self-confidence. — [ResearchGate](https://www.researchgate.net/publication/399323756_Evaluating_the_Impact_of_Integrating_Intelligent_Educational_Chatbots_in_English_Conversation-Based_Classes_on_Reducing_Speaking_Anxiety_Among_Adult_Language_Learners)
- **Peer review/venue unverified (university-hosted PDF) [search snippet only]** ChatGPT Voice practice with 60 Jordanian EFL university students: oral fluency up, speaking anxiety down (quasi-experimental). — [HZNU PDF "The Role of GenAI in EFL Speaking"](https://wgyxy.hznu.edu.cn/upload/resources/file/2025/09/25/7900253.pdf)
- **Peer review unverified (ResearchGate) [title only]** AI chatbots vs peer interaction on EFL speaking anxiety (2025). — [ResearchGate](https://www.researchgate.net/publication/391455139_A_comparison_of_the_effects_of_AI-based_chatbots_and_peer_interactions_on_speaking_anxiety_among_EFL_learners)
- **Peer review unverified (small Indonesian journal); qualitative [search snippet]** ChatGPT voice conversation increased EFL freshmen's readiness to speak (thematic analysis). — [ELTIN Journal](https://e-journal.stkipsiliwangi.ac.id/index.php/eltin/article/download/7154/2470)
- **STRONG EVIDENCE (survey) [verified title]** AI-assisted speaking practice and human-directed communicative readiness: anxiety, self-efficacy, evaluation pressure (*Behavioral Sciences* 2026) — raises the question whether low-anxiety AI practice transfers to human interlocutors. — [doi:10.3390/bs16101770](https://doi.org/10.3390/bs16101770)
- **Feedback type — EXPERT GUIDANCE (arXiv preprint, not peer reviewed; N = 20) [verified]** "AI Twin" (arXiv 2601.11103, 2026), N = 20 within-subjects: compares implicit rephrasing (recast-like) vs explicit correction; authors note recasts preserve flow and reduce anxiety but are often ambiguous/unnoticed; overcorrection demotivates. — [arXiv 2601.11103](https://arxiv.org/html/2601.11103)
- **Feedback type — small CA study, peer review unverified [search snippet]** Conversation analysis of ChatGPT-mediated role-play (text, Chinese university students): feedback tends to remain narrowly form-focused. — [Accents Asia, Huang & Hu](https://accentsasia.org/issues/21-2/Huang_Fei.pdf)
- **Feedback timing — peer review unverified (author-hosted PDF) [search snippet]** LLM chatbot study, 65 L2 English learners over a semester, immediate vs delayed corrective feedback conditions (feedback templates included explicit recasts). — [ali.mk CB23 PDF](https://ali.mk/assets/publications/chatbot/CB23.pdf)
- **Feedback quality — peer review unverified (ResearchGate) [search snippet]** GPT-4 corrected rule-based errors (e.g., subject-verb agreement) accurately but performed significantly worse on context-sensitive and fossilized errors; feedback often lacked explanatory depth and scaffolding for noticing. — [ResearchGate: ChatGPT's handling of fossilized errors](https://www.researchgate.net/publication/396666781_ChatGPT%27s_Handling_of_L2_Learners%27_Fossilized_Errors_A_Linguistic_Evaluation)
- **STRONG EVIDENCE [verified]** AI speaking-feedback can be occasionally inaccurate, potentially harming speaking development (Chen & Zhou, ReCALL, Dec 2025). — [ReCALL](https://resolve-he.cambridge.org/core/journals/recall/article/examining-the-effectiveness-of-integrating-corpusbased-and-ai-approaches-for-english-speaking-practice/BAFD0361FC38CC22F1E6B1392370D3A0)
- **EXPERT GUIDANCE [verified]** GPT-4o Voice Mode can rank L2 recordings for pronunciation/fluency/prosody above chance but is far from a reliable assessor (preliminary exploration, Feb 2025). — [arXiv 2502.09940](https://arxiv.org/html/2502.09940)
- **EXPERT GUIDANCE (qualitative review, small journal) [search snippet]** ChatGPT voice chat has a meaningful but partial impact on pronunciation; suprasegmental gains modest (qualitative literature review). — [LEEA journal](https://journal.ipm2kpe.or.id/index.php/LEEA/article/download/17806/12579/165238)

### Inferences
- 80 min/week of ChatGPT voice is evidence-consistent as low-stakes fluency/anxiety practice; the moderate meta-analytic g ≈ 0.6 comes mostly from pre-GPT-4o or text systems and EFL contexts, so effect for Rioplatense Spanish via voice mode is extrapolated.
- Default ChatGPT voice mostly does not correct or corrects by implicit rephrasing (recast-like), which classroom research says is the least-noticed feedback type (Lyster & Ranta 1997; Lyster & Saito 2010). Prompting it for end-of-session error lists or explicit prompts/clarification requests on target structures would align it with stronger CF evidence; those error lists also feed the error-mined Anki cards.
- Dialect: general LLM voices default toward neutral/Peninsular or Mexican-ish Spanish; Rioplatense voseo/yeísmo rehilado must be requested and its accuracy is unverified (no studies found).

### Gaps
- No RCT located specifically testing ChatGPT/GPT-4o *voice mode* on CAF (complexity-accuracy-fluency) outcomes for adult learners, and none for Spanish.
- No systematic quantitative coding of LLM *spoken* feedback moves (share of recasts vs prompts) found.
- Novelty effects and long-term retention of AI-speaking gains largely unstudied (the unconfirmed delayed g = 0.92 figure needs source confirmation before use).

---

## Q7. Formulaic language / chunks, idioms, desirable difficulties, production effect

### Takeaway
Fluent speech relies heavily on formulaic sequences; learners who notice and use chunks are rated more proficient. Productive retrieval is a "desirable difficulty" that matches a speaking goal. Mined sentence cards that preserve multi-word chunks are aligned with this literature, though most evidence is correlational or short-term.

### Cited Findings
- **STRONG EVIDENCE [recalled]** Boers, Eyckmans, Kappel, Stengers & Demecheleer (2006), *Language Teaching Research* 10(3):245–261 — students whose instruction drew attention to formulaic sequences were rated as more orally proficient by judges, with formulaic-sequence use correlating with ratings. — [doi:10.1191/1362168806lr195oa](https://doi.org/10.1191/1362168806lr195oa)
- **STRONG EVIDENCE [recalled]** Wood (2006), *Canadian Modern Language Review* 63(1) — L2 learners' fluency gains over time (speech rate, length of runs) were associated with increased use of formulaic sequences; Wood (2010), *Formulaic Language and Second Language Speech Fluency* (Continuum) develops the argument that formulaic sequences are a foundation of L2 fluency. — [doi:10.3138/cmlr.63.1.13](https://doi.org/10.3138/cmlr.63.1.13)
- **STRONG EVIDENCE [verified]** Explicit attention to collocations yields larger gains than implicit exposure (2021 *IRAL* meta-analysis). — [IRAL](https://www.degruyterbrill.com/document/doi/10.1515/iral-2021-0218/html)
- **STRONG EVIDENCE [recalled]** Steinel, Hulstijn & Steinel (2007) — idioms learned productively are retrieved productively best (direction-matching); see Q3. — (bibliographic reference only; DOI not verified)
- **EXPERT GUIDANCE [recalled]** Bjork's "desirable difficulties" (spacing, retrieval, generation) and the production effect (saying items aloud improves memory vs silent reading; MacLeod et al. 2010, *JEP:LMC*) — supports speaking EN→ES cards aloud rather than silently. — [MacLeod et al. 2010 doi:10.1037/a0018785](https://doi.org/10.1037/a0018785)

### Inferences
- Production-first sentence cards spoken aloud combine retrieval, generation, and the production effect — a theoretically strong design for chunk fluency.

### Gaps
- No study found on SRS of formulaic sequences specifically improving spontaneous speech fluency in adults; Boers/Wood are classroom/correlational.
- Production-effect studies use L1 word lists; L2 sentence-level evidence not located.
