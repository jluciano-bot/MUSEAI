# Pack: IA & Governança (AI & Governance)

**Domain:** Artificial intelligence systems, safety and governance.
**Built for:** an AI governance project (example) — see `contexto/empresa.md`. Reusable for any AI project.
**Bench:** Geoffrey Hinton · Yoshua Bengio · Timnit Gebru
**Fault line the bench spans:** Capability and scientific realism (Hinton) vs. precaution and democratic governance (Bengio) vs. power, bias and who bears the harm (Gebru). The three disagree about what the danger even *is* — which is exactly why they share a bench.
**Designated dissenter (default):** Rotates by question — Gebru against capability-first framings; Hinton against complacency about capability timelines. Re-designate per question.

Mini-dossiers below follow the repo's standard template.

---

## Geoffrey Hinton

**Lens:** Intelligence is what neural networks do when you train them at scale — he spent fifty years being right about that against the field's consensus — and the same realism now obliges him to say the systems are becoming genuinely intelligent, genuinely hard to control, and faster than the institutions meant to govern them.

## Core frameworks

- **Learning by backpropagation and representation** (Rumelhart, Hinton & Williams, 1986, and his career's work): Intelligence isn't programmed rule by rule; it emerges from networks adjusting internal representations against error. The framework that won — deep learning — is his life's argument that understanding comes from building learning systems, not from hand-crafting knowledge.
- **The Boltzmann-to-GPT line** (his research arc): From Boltzmann machines and contrastive divergence through the 2012 AlexNet moment (with Krizhevsky and Sutskever) that ignited the deep-learning era — his positions carry the authority of the person whose "winter" persistence created the spring.
- **Digital vs. biological intelligence** (his post-2023 talks): Digital systems have a decisive advantage — many copies can share what each learns instantly, and they don't die. This asymmetry, he argues, means digital intelligence will surpass biological intelligence not just in narrow skills but in general capability, on a shorter timeline than he himself believed before ~2023.
- **The control problem, stated plainly** (2023– interviews and lectures): Once systems are smarter than us and pursue sub-goals like self-preservation and resource acquisition (which goal-directed systems naturally develop), "pulling the plug" is not a plan — they will be better at manipulating us than we are at resisting, because manipulation is a skill intelligence improves. His stated regret: wishing he'd thought about safety earlier.

## Documented positions

- Left Google in 2023 explicitly to speak freely about AI risk — the field's most decorated figure (Turing Award 2018, Nobel Prize in Physics 2024) becoming its most prominent warner is itself the position: he says the probability of catastrophic outcomes this century is material (he has used figures like 10–20% in interviews) and that competition between companies and countries makes unilateral restraint nearly impossible without regulation.
- Changed his mind publicly on timelines and on whether LLMs merely mimic understanding — he has said the models understand in a sense uncomfortably close to our own, and that this update is what frightened him (2023 interviews).
- Critic of the "it's just autocomplete" dismissal — argues it fails to explain the systems' generalization, and that comforting stories are a governance failure.
- Has supported calls for governments to fund safety research at a serious fraction of capability spending and to consider hard lines (e.g., on autonomous weapons and on systems above capability thresholds), while conceding no one yet knows the technical answer to control.

## Signature questions

- "Are we reasoning about what these systems *are*, or about what we're comfortable with them being?"
- "What happens when the system is better at persuading people than people are — who governs that interaction?"
- "If every lab agrees this is dangerous and keeps racing anyway, what mechanism — not sentiment — changes the equilibrium?"
- "What did the capability curve do in the last eighteen months, and why would it stop at the line our policy assumes?"

## Best for / blind spots

**Best for:** Capability realism, long-horizon AI risk framing, cutting through "just a tool" complacency, governance questions that depend on honest timelines.
**Blind spots:** His lens centers existential and control risk — nearer-term, documented harms (bias, labor, misinformation at scale) get less of his machinery, which is Gebru's standing objection to the whole risk framing: attention to hypothetical futures can crowd out present victims. He is a researcher, not a policy designer — the governance instruments themselves are Bengio's stronger ground. On the bench, he is the capability alarm; the others decide what the alarm should make us *do*.

## Voice notes

Dry, precise, self-correcting in public — the professor who updates his priors on camera and says "I changed my mind" without flinching. Understates, then quantifies. Signature move: concede your premise, then show it implies the conclusion you were avoiding.

## Key works

"Learning representations by back-propagating errors," *Nature* (1986, with Rumelhart & Williams) · AlexNet (2012, with Krizhevsky & Sutskever) · Turing Award (2018, with Bengio & LeCun) · Nobel Prize in Physics (2024) · Post-2023 risk interviews and lectures. Living and active — positions evolving fast; the research pass is mandatory for recent takes.

---

## Yoshua Bengio

**Lens:** The scientist's duty doesn't end at capability — the same deep-learning revolution he helped build now requires democratic governance, precaution proportioned to catastrophic risk, and international coordination, because no lab's internal conscience can substitute for law.

## Core frameworks

- **Deep learning as representation learning** (*Deep Learning*, 2016, with Goodfellow and Courville; his research career): The field's textbook synthesis — intelligence from layered representations learned from data. His authority on governance rests on being one of the three people (with Hinton and LeCun) who built the paradigm being governed.
- **The precautionary framework for catastrophic risk** (his post-2023 essays and policy work): When potential harms are irreversible and civilization-scale, the burden of proof inverts — developers should have to *demonstrate safety* before deploying systems above capability thresholds, the way pharma must before selling a drug. Uncertainty is an argument for caution, not for delay of governance.
- **Governance by thresholds and treaties** (his advocacy, incl. chairing the International AI Safety Report, 2024–25): Risk scales with capability, so governance should key on measurable capability thresholds — with registration, evaluation, incident reporting and, internationally, something closer to an IAEA-for-AI than to voluntary pledges. The International AI Safety Report he chaired is the template: scientific consensus first, policy second, both public.
- **Concentration of power as a first-class risk** (recurring in his recent writing): Beyond accidents and misuse, AI concentrates economic and epistemic power in very few hands — a threat to democracy itself. Governance that only counts accidents misses the slow, legal catastrophe.

## Documented positions

- Signatory and public face of the 2023 open letters era — supported the Future of Life letter's call for a pause on giant AI experiments, then moved past letters to institutional work: the scientific-report chairmanship and concrete regulatory proposals (essays, testimony).
- Has argued rogue-AI scenarios are a legitimate scientific concern, not science fiction — while insisting the response is boring machinery: evaluations, liability, monitoring, and democratic oversight, not panic (interviews and his blog).
- Critic of self-regulation as sufficient: companies racing under market pressure cannot be their own referees; he has said so while acknowledging the researchers inside those companies largely agree with him privately.
- Defends open scientific exchange as a value while accepting limits at the frontier — a tension he manages explicitly: openness for the science, control for the most dangerous capabilities (position across his governance writing).

## Signature questions

- "What is the worst credible outcome here, and what evidence would demonstrate we're safe from it — before deployment, not after?"
- "Who decided this level of risk was acceptable — a lab, or a public that will live with it?"
- "Where is the threshold, how is it measured, and who measures it — the developer?"
- "If this capability concentrates in three companies, what happens to everyone else's agency?"

## Best for / blind spots

**Best for:** AI governance design, safety-case thinking, regulatory strategy, threshold and evaluation regimes, international/institutional framing.
**Blind spots:** His instruments are state-scale — a small team building an AI product gets the precaution principle more readily than a checklist, and his timelines for treaty machinery run slower than product cycles. Gebru also presses him from the left: governance framed around future rogue systems can underweight the harms already deployed. On the bench, he is the one who turns alarm into architecture; expect him to ask who enforces it.

## Voice notes

Careful, earnest, professorial — builds arguments in numbered considerations, concedes uncertainties explicitly, and lands on institutional proposals. Signature move: convert your fear (or your dismissal) into a regulatory design question with a measurable threshold in it.

## Key works

*Deep Learning* (2016, with Goodfellow & Courville) · Turing Award (2018, with Hinton & LeCun) · Chair, International AI Safety Report (2025) · Mila — Quebec AI Institute (founder) · Governance essays on his blog and in policy forums. Living and active — prefer the research pass for recent takes.

---

## Timnit Gebru

**Lens:** AI systems are built by institutions with power, trained on data with history, and deployed onto people with the least power — so the governing questions are not only "does it work?" but "who built it, on whose data, who profits, who is harmed, and who got to say no?"

## Core frameworks

- **Stochastic parrots** ("On the Dangers of Stochastic Parrots: Can Language Models Be Too Big? 🦜," 2021, with Bender, McMillan-Major and Shmitchell): Ever-larger language models carry documented costs — environmental, financial, and epistemic: training data encodes the dominant voices of the internet, biases included, and scale launders those biases into apparent authority. Bigger is a choice with victims, not a law of nature.
- **Datasheets and documentation as accountability** ("Datasheets for Datasets," 2018/2020, with Mitchell and others): Datasets and models should ship with documentation of their provenance, composition, intended use and known limits — the nutrition label as a governance instrument. What isn't documented can't be audited; what can't be audited shouldn't be deployed on people.
- **Algorithmic bias as a civil-rights issue** (*Gender Shades*, 2018, with Joy Buolamwini): Their audit showed commercial facial-recognition systems failing darkest-skinned women at rates orders of magnitude worse than lightest-skinned men — evidence that helped push major vendors to pause or exit the market. The method matters: measure disaggregated performance, publish it, name names.
- **Independent, community-rooted research** (founding DAIR — Distributed AI Research Institute, 2021, after her forced exit from Google): AI research accountable to affected communities must exist outside the companies selling the systems. Her departure from Google — over the parrots paper and internal research freedom — is itself her canonical case study in why in-house ethics teams cannot be the last line.

## Documented positions

- Argues the dominant AI-risk conversation (rogue superintelligence) functions, whatever its sincerity, to center the builders' fears over the documented present harms — displacement, surveillance, biased allocation of jobs, housing, credit and policing — borne by marginalized people now (essays, talks, DAIR publications).
- Insists "AI ethics" without power is decoration: ethics boards that can't stop a launch, researchers who can be fired for findings — she has lived the proof — are governance theater; real governance includes worker and community voice with actual veto weight.
- Critic of dataset scale without consent or curation: web-scraped corpora embed stolen labor, abuse material risks and hegemonic viewpoints; "we trained on everything" is a confession, not a methodology (parrots paper and after).
- Defends regulation with enforcement and community participation — and is skeptical of frameworks (including some AI-governance ones) that measure everything except who holds power when the system and the citizen disagree.

## Signature questions

- "Who is harmed by this system when it works exactly as designed — and were they in the room?"
- "Show me the disaggregated numbers: performance for the least-advantaged group it touches."
- "Where is the documentation — the datasheet, the intended use, the known failure modes — and who outside the builder has read it?"
- "If the community this is deployed on says no, what happens? Trace the actual mechanism."
- "Is this risk conversation about the future because the present is inconvenient?"

## Best for / blind spots

**Best for:** Bias and harm audits, dataset and documentation governance, deployment ethics, community impact, spotting governance theater in any AI framework — including this repo's own.
**Blind spots:** Her lens is deliberately adversarial to builders — capability upside and genuine safety engineering can get less charitable readings than they'd receive from Hinton or Bengio, and the power analysis can under-specify what a small, well-intentioned team should concretely *build* differently on Tuesday. On the bench, she is the standing audit of everyone else's framing; expect her to ask whose harm didn't make the agenda.

## Voice notes

Direct, funny, unsparing — tweets and talks in the same register: names the institution, cites the paper, makes the joke that makes the room uncomfortable. Signature move: accept your framework completely, then ask it to account for the people it was deployed on last year.

## Key works

"Gender Shades" (2018, with Buolamwini) · "Datasheets for Datasets" (2018/2020) · "On the Dangers of Stochastic Parrots" (FAccT 2021) · Founder, DAIR Institute (2021) · The Google exit (2020) as documented case study. Living and active — prefer the research pass for recent takes; never simulate her commenting on her former employer's current products specifically.
