# What was found: Turn a site's rules into tests

From the sweep on 28 December 2026. AI agents did the searching and judging, and nobody was interviewed. Only a few of these sources were reopened by hand, so check one before you quote it.

**Verdict:** Research question, not a business, 2 out of 5. How sure: medium.

## The version worth testing
Use one site's written rules and incident history only to list the rare or dangerous situations nobody can safely record there, then check whether a world model that takes robot commands (including JEPA-style models, which produce no video to inspect) predicts the harmful result, with each result linked to its source sentence. This would be an add-on to replaying real recorded runs from the site, not a replacement for them.

## Closest company or paper
ICAT (NeurIPS 2026 poster, https://arxiv.org/abs/2604.16405) already does the central step. It turns safety guidance and incident reports into 909 test cases for video world models, and ties each guidance-based case to a specific clause or guideline. The difference: it is a fixed public benchmark, not one site's own documents. It gives no accept or reject decision, and it says it does not directly evaluate latent-dynamics models or closed-loop control and is not a certification procedure. The closest seller is TÜV SÜD, whose VIVALDI certification checks driving-simulation platforms against over 100 requirements (https://www.appliedintuition.com/blog/tuv-sud-vivaldi-certification). That covers driving tools, not a robot site's rules.

## Who might pay
No one was found paying for the site-level version. The believable group is small: robot teams that use a world model to approve robot policies, and the cases found do this checking with their own staff. The only firm outside need is in driving, where makers of driving software and simulator vendors must show their simulation tools are credible under UN R171 or EU Regulation 2022/1426. TÜV SÜD and vendors such as Applied Intuition already serve that need, and 51Sim presented a credibility method covering generative simulation in November 2026.

## Biggest risk
Replaying a modest set of real runs from the site may find the errors that matter, leaving the rule-based test with nothing to add. The main error measured so far is ordinary: real successes shown as clean failures. Written safety rules would probably not reveal that, though this last point is an inference, not a published result.

## The judge's reasons
Promise drops from 3 to 2. All three skeptics said "wounds it", and the pages I opened support them.

1. The method is largely taken. Round 2 listed "rules into situations, run a world model, link to the source sentence" as missing. ICAT does most of that: 308 of its 350 stored risk records come from 61 standards or guidance sources. A second benchmark, Embodied-SafeWorld (December 2026), also builds hazard scenes for video world models. It starts from broad safety concepts, not documents, and scores whether the generated robot behaviour is safe, not whether the prediction is true.

2. The simple fix mostly wins. A study of 419 real robot trials found a world model that ranked policies perfectly while getting 46% of single verdicts wrong, almost all of them real successes shown as failures. Its authors suggest first auditing a model by replaying real trials from the target setup. Replay is not a full answer: in closed-loop use, agreement was only 48-52%, against 71% between repeated real trials.

3. No buyer was found. My own search for customers asking for this also found none. That is an absence of evidence, not proof.

Why not "drop": a real question is still open. ICAT names latent-dynamics and closed-loop models as future work needing new interfaces and validation. A July 2026 paper says no accreditation procedure exists yet for fully generative world models. Replaying normal runs also cannot cover events too dangerous to record.

Why not "worth testing": the only outside need with legal force is in driving, and it concerns a carmaker's or vendor's simulation tools, not a site. Existing certifiers and vendors already work on it. Whether their certification handles learned simulators well is not established, and that is the one route that could raise this score.

Where the skeptics differed: the newness skeptic kept a site-level go/no-go test alive, while the simpler-fix skeptic kept only an add-on for rare dangers. I side with the add-on, because a go/no-go decision needs real runs at the site anyway.

Not checked: papers citing ICAT were not traced one by one, whether ICAT's code can run on someone else's documents is unknown, and no buyers were contacted. An article on XPeng's UN R171 claims, the Stanford Law post and a trade-press piece on world models grading robots were blocked, so none is used here. The claim that teams do this checking in-house rests on the buyer skeptic's pages, which I did not reopen. All 3 of my searches were used.

## The three attacks
### It isn't new: wounds it

The core method is already published, and round 2 missed it. ICAT (Shenzhen University; arXiv 2604.16405, first posted 2026-03-31, revised 2026-10-18, listed as a NeurIPS 2026 poster) builds tests of world models out of written safety documents.

What ICAT does, from its text:
- Its 909 test cases trace to 350 stored risk records from 88 sources. 61 of those sources are standards or guidance, and they supply 308 of the 350 records. So it is mostly a standards-to-tests method, despite the word 'incident' in its name.
- Each case derived from a standard must cite the clause it came from. 'Do not do X' rules are turned into the forbidden action, and the model is asked to show what happens.
- It takes a description of a setting and a robot (its example is an assembly workshop with a six-joint arm), pulls the relevant records and writes cases for that setting. It covers homes, labs and factories.
- The thing tested is the world model itself. Six video generators were run, and strict success on a case needs the scene, the action and the consequence all to be right. The best reached 23.5% on its conditional strict-success measure, counting the best of eight tries.

Round 2 listed as missing 'a tool that turns written rules into situations, runs a world model on each and gives pass or fail per rule linked to the source sentence'. ICAT covers the situations, the runs, a strict success measure and the link to the clause. What it lacks is one customer's own documents, a pass/fail total per rule, and a go/no-go decision.

The checking half is also free. NVIDIA's Cosmos Evaluator (Apache 2.0) lets a user write fixed questions with a correct answer for a generated video; its documentation example asks whether safety cones are visible. It returns an overall pass only if every question gets the expected answer. Applied Intuition says it already runs Cosmos Evaluator checks on batches of generated driving data. Those checks cover appearance and object positions, not a site's rules.

The 'must be approved before use' idea is published too. A July 2026 Technical University of Munich paper says a world model must be accredited before its verdicts count, and sets out five levels, including a declared range of conditions where it is valid.

Why this is not a kill:
- No company, tool or paper I opened takes one site's own documents and issues an accept or reject decision for that site.
- ICAT is a fixed public benchmark. Its headline scores come from human raters, it does not directly test models that predict in latent space (which leaves out JEPA models), and it says it is a diagnostic benchmark, not a certification procedure.
- I found no public plan from NVIDIA or Applied Intuition to add the site-rules step. That they could is my inference, not something they say.

### A simpler fix works: wounds it

Three plain fixes cover most of the idea, and the text-to-test step has already been published. No source shows that a fix fully replaces the idea, so this wounds it and does not kill it.

1. REAL RUNS AT THE SITE ARE THE BETTER TEST. A December 2026 study paired 419 real robot trials with world-model runs. It advises checking a model by replaying real trials from the target setup before trusting its verdicts on a new policy. Its main error was ordinary: tasks that succeeded in reality were drawn as clean failures. One model got 46% of single verdicts wrong, almost all this way. My inference: a site's written rules would not reveal this error, because rules describe what is forbidden, not whether a block lands on a plate. EU rules for fully automated vehicles take the same line. Simulation tools must be shown to match physical tests, and "Simulation shall not be a substitute for physical tests" in the required test set.

2. AN ORDINARY SIMULATOR CAN BEAT THE WORLD MODEL. PolaRiS turns a 2-5 minute video scan of a real scene into a physics simulator. Its scores matched real policy scores with average correlation 0.9, and 0.81 in the worst of six scenes. In the same paper the open Ctrl-World video model invented object behaviour and ranked policies wrongly. Fern, which builds both kinds, says changing an object, the lighting or the layout is a setting in a physics simulator but means new data and retraining for a world model.

3. PUT THE SITE'S RULES ON THE ROBOT. LabGuard turns written lab rules and manuals into live checks that pass, change or block each robot action; unsafe events fell from 39.5% to 23.8%, in simulation only. RoboGuard cut unsafe plans carried out under attack from over 92% to below 3%, in simulation and real tests. Both enforce the rules whichever model is used.

4. THE CORE STEP IS PUBLISHED, AND TODAY'S MODELS MOSTLY FAIL IT. ICAT (NeurIPS 2026) turns incident reports and safety guidance, including OSHA rules, into 909 test cases for video world models. Each standard-derived case is tied to a specific clause. The best of six systems fully passed 13.3% of cases, even when the best of eight attempts was counted. A strict pass mark would therefore reject every system it tested. It also needed people to check sources and images and to score the videos; an automatic judge agreed with people only moderately on outcomes (kappa 0.46 to 0.51).

EVIDENCE AGAINST MY SIDE
- Replay alone is not enough. In the 419-trial study the order of the models changed once the policy acted inside the world model, and GigaWorld-1 calls that the stricter test. The fair plain fix is replay plus some real runs.
- WorldSimProbe found that accuracy on usual robot motions carries over only weakly to unusual ones, so replaying normal runs can miss failures.
- ICAT shows that tests made from text do expose real faults in rare, dangerous cases that nobody would stage.
- Not every world model is poor: RoboWorld reports 0.989 correlation with a real-robot leaderboard. That measures ranking of policies, not single pass/fail verdicts.
- I found no study comparing a rule-derived test with replay at the same site.

### Nobody would pay: wounds it

As worded (one site's rules turned into a pass/fail test of the world model), I found no buyer. A search for tenders or customer requirements asking for this returned none. That is an absence, not proof, so I do not call it a kill.

WHO WOULD HAVE TO BUY
1. Site owners. They judge the robot, not the simulator behind it. Mercedes-Benz and GXO are the clearest public cases. The Mercedes result was reported as a success rate from work on live production lines. GXO's plan for up to 1,000 Apollo robots depends on agreed performance, safety and operating targets, with joint trials starting in 2027. The article I read on these mentions no simulator approval. If the robot must pass a physical trial anyway, a certificate for the simulator adds little for the site owner.
2. Teams that use a world model to approve robot or driving software. This group is small. A November 2026 review lists 27 world builders and robot-model makers. Only seven have a cited comparison of simulated and physical task results, and several of those use physics simulators. My own count of organisations publicly using a learned world model to judge policies is about ten: 1X, Runway, Wayve, Waabi, GigaAI, One Robot, Fern and a few others. Most of these build or sell the world model themselves.

WHAT THEY DO NOW: BUILD IT THEMSELVES
- 1X says it built its world model to solve its own evaluation problem, and the review lists its check against blind real runs.
- Wayve reports its own studies comparing GAIA-3 with on-road experiments.
- Luma advertised a job to build the harness showing whether its world model is good enough to train robots on.
- xDOF advertises $180k-300k a year for a role that includes measuring how well simulation predicts reality.
- One Robot advertises $150k-275k for its evaluation layer.
So money is spent on this job, but as salaries, and I found no outside contract.

SELLERS GIVE IT AWAY OR BUNDLE IT
- Parallel Domain includes a quality report with every reconstruction.
- NVIDIA's Cosmos Evaluator is free under Apache 2.0.
- GigaAI says it releases its benchmark, code, models and data.
- Shuixiang, the nearest announced version, sells data. It describes evaluation as an extension of that, and it tests the robot's model and task completion, not the simulator.

THE PRODUCT HAS A LOGIC PROBLEM TODAY
A December 2026 study with 419 real trials found a world model could rank three policies perfectly yet get 46% of individual verdicts wrong and understate success by 43 points. An honest site test would often say 'fail'. Finding that out needs paired real runs at the site, which is the boring alternative. Fern also says a changed object, light or layout means new data and retraining, and it points customers who want to vary the scene to physics simulation.

WHERE MY SIDE IS WRONG: DRIVING
There is a real, rule-driven need there. EU Regulation 2022/1426 requires evidence that simulation tools are credible and suit the vehicle's operating conditions. Applied Intuition says simulation results count under UN R171 only if the tools passed a credibility assessment, and that teams can spend months defending tool choices. It obtained TÜV SÜD's certification in August 2026. Wayve's validation work with Warwick is funded by a UK government grant. But this need is already served by TÜV SÜD and by simulator vendors who pass the certificate on to customers. The buyer is the carmaker or simulator vendor, not a site.

NEIGHBOURING COMPANIES
Foretellix, the best-known company in driving validation, had raised $135 million and cut 29 people, about 18% of staff, in January 2026. It blamed efficiency and AI tools and claimed growth, so this is only a mild warning. AWS ended its general robot simulation service, RoboMaker, on 10 September 2025. That is a loose comparison, and I could not open an article giving the reason. I found no company that tried this exact product and then closed or changed direction.


## Sources
- https://arxiv.org/abs/2604.16405: ICAT abstract, accepted as a NeurIPS 2026 poster. Builds 909 test units for video world models from incident reports and safety guidance; the best of six systems reached 23.5% conditional strict success with best-of-eight selection.
- https://www.alphaxiv.org/abs/2604.16405.md: Text copy of the ICAT paper, read in the relevant sections, not cover to cover. 61 standards or guidance sources supply 308 of 350 risk records, each tied to a clause or guideline. Best full success is 13.3%. It says it does not directly evaluate latent-dynamics models or closed-loop control and is not a certification procedure, and it names those models as future work.
- https://arxiv.org/abs/2612.26425: 419 paired real robot trials. A world model ranked policies in the exact real order but got 46% of verdicts wrong, almost all real successes shown as failures. Closed-loop agreement was 48-52%, against 71% between repeated real trials. The full text suggests first auditing a model by replaying real trials from the target setup.
- https://arxiv.org/abs/2612.21936: Embodied-SafeWorld, December 2026. Generates paired hazardous and safe tasks, including a set for video world models, from broad safety concepts and not from a site's documents. It scores the safety of the generated behaviour, not whether the prediction matches reality.
- https://arxiv.org/html/2607.07196: July 2026 paper: a world model used as a judge must itself be certified; says no accreditation procedure yet exists for fully generative world models and proposes five levels, including a declared range of valid conditions.
- https://www.appliedintuition.com/blog/tuv-sud-vivaldi-certification: August 2026 company post. Says simulation results count under UN R171 only if the tools passed a credibility assessment, and that TÜV SÜD certified its platform against over 100 requirements, so customers do not have to defend the tool themselves.
- https://eur-lex.europa.eu/eli/reg_impl/2022/1426/oj/eng: Annex III Part 4 sets out how simulation tools used to validate automated vehicles are assessed for credibility. The manufacturer produces the evidence, the authority examines it, and the outcome defines the range in which the tool may be used. Applies to driving, not robot sites.
- https://www.asam.net/program-7/ai-driven-high-fidelity-autonomous-driving-simulation-and-quantitative-credibility-evaluation/: Programme entry for a 51Sim talk on 5 November 2026 presenting a credibility evaluation framework aligned with UN R171, for simulation that uses neural reconstruction and generative methods. Abstract only.
- https://ground.foresightflow.org/: November 2026 review, read by keyword. Of 27 world builders and robot-model makers, seven have a cited comparison of simulated and physical results, and it located no case of a world being accepted in a named safety case.
- https://news.pedaily.cn/202612/573360.shtml: December 2026 funding news. Shuixiang says it can agree completion standards with a site, test models on them and leave an agreed acceptance standard. The thing tested is whether a model or robot can do the job, not whether a world model predicts correctly.
- https://arxiv.org/html/2604.16405v1: First version, method through conclusion read. Input is a setting plus a robot; prohibitions are turned into the forbidden action; the strict success measure needs scene, trigger and outcome all correct. It claims to open-source the benchmark, but no code or data link was found in the page.
- https://raw.githubusercontent.com/nvidia-cosmos/cosmos-evaluator/main/docs/checks/attribute_verification.md: Cosmos Evaluator accepts user-written fixed questions with correct answers and returns an overall pass only if every check passes. The example asks whether safety cones are visible. It does not read manuals or create situations.
- https://raw.githubusercontent.com/nvidia-cosmos/cosmos-evaluator/main/README.md: Four free checks on generated video (invented motion, object positions, requested attributes, physical plausibility), and advanced users can build custom checks. GitHub shows the repository was created 2026-03-06, last pushed 2026-11-03, under Apache 2.0.
- https://www.appliedintuition.com/engineering-blog/world-foundation-models-from-research-to-reality: 2026-06-18 post: Applied Intuition runs its own quality and geometry measures plus NVIDIA's Cosmos Evaluator on batches of world-model output for driving. No mention of tests built from a site's rules or a standard.
- https://www.nvidia.com/en-eu/ai-trust-center/physical-ai/safety-certification.md: NVIDIA runs an accredited Halos inspection lab, now expanded from vehicles to robotics, that certifies sensors, software stacks and makers' products. The part of the page I read does not mention certifying world models or simulators.
- https://jobs.icehouseventures.co.nz/companies/antioch-2-7e6dbf21-6168-44b1-bd06-117a4664c978/jobs/65870247-simulation-engineer: Antioch (robot simulation company) advertised a role that defines test plans and acceptance criteria for simulation accuracy for each customer and use case. The part I read concerns physics and sensor simulation, not learned world models; the advert is closed and was posted over 6 months ago.
- https://www.dnv.com/services/assurance-of-digital-twin-solutions-223819/: DNV sells independent checking of digital-twin products against stated claims and issues an assurance statement. It does not mention world models or tests generated from site rules.
- https://dnv.com/research/review-2022/featured-projects/simulation-trust-center-and-dtyard: DNV describes its 2021 recommended practice for assuring simulation models according to the risk of a specified use, and a pilot using assured models for a ship approval. This is an older, non-learned version of the same trust problem, outside driving.
- https://arxiv.org/abs/2512.02622: RULER-Bench abstract (2025-12-02): checks video generators against rule categories with a checklist per video, scored by a language model. The rules are general reasoning rules, not site rules.
- https://arxiv.org/abs/2612.13258: WorldAA abstract (December 2026): an extensible toolkit that matches models to benchmarks, covering 20 models and 24 benchmarks. No mention of building tests from documents.
- https://law.stanford.edu/2026/07/29/world-models-and-the-validity-of-the-learned-environment/ (not opened): Blocked. A search summary says it argues that whoever deploys a system must show the learned environment is valid for its intended use. Not relied on.
- https://arxiv.org/abs/2512.16881: PolaRiS. Abstract and full HTML opened. Builds a physics simulator of a real scene from a 2-5 minute video; average correlation 0.9 with real policy scores, 0.81 in the worst of six scenes. In the same comparison the open Ctrl-World video model hallucinated object interactions and mis-ranked policies (rank-violation score 0.22). Limit: policies needed extra training on simulated data before the scores matched well.
- https://arxiv.org/abs/2606.31045: LabGuard. Turns written lab rules, manuals and procedures into live checks on robot actions; unsafe events fell from 39.5% to 23.8%. The authors say the evaluation is simulation-only and does not establish real lab safety.
- https://arxiv.org/abs/2503.07885: RoboGuard, abstract opened. Grounds pre-set safety rules in the robot's surroundings and enforces them on plans; unsafe plans carried out under worst-case attacks fell from over 92% to below 3%, in simulation and real-world experiments.
- https://fern.bot/blog/world-models-vs-physics-simulation: A company that builds both kinds of simulator says a world model needs new data and retraining when an object, lighting or layout changes, while a physics simulator changes a setting. It compares world-model output with real recordings held out of training. Vendor claims, not independent results.
- https://arxiv.org/abs/2510.04354v1: SureSim. Combines a small set of paired real and simulated runs with many simulated runs, saving over 20-25% of hardware testing. Includes a case where the gap to reality was too large for simulation to help beyond real trials alone. Tested with a physics simulator, not a world model.
- https://arxiv.org/abs/2608.09298: WorldSimProbe. Evidence partly against my side: across six world models, accuracy on usual robot motions carried over only weakly to other motions and to how objects respond, so replaying ordinary runs can miss failures. The comparisons use simulators as the reference, not a real site.
- https://arxiv.org/abs/2607.02642: GigaWorld-1. Abstract and full HTML opened. Evidence partly against my side: says letting the policy act inside the world model is a stricter check than replay quality, and that some competing models were over-confident about success.
- https://arxiv.org/abs/2607.01060: RoboWorld. Evidence against 'world models are too inaccurate': reports correlation 0.989 with a real-robot leaderboard. The paper says this covers eight policies and measures ranking, not single verdicts.
- https://www.unite.ai/how-to-evaluate-humanoid-robot-success-rates/: Contributed opinion article, 17 Dec 2026. Mercedes-Benz result was a success rate on live production lines. GXO's plan for up to 1,000 Apollo robots depends on agreed performance, safety and operating targets, with joint trials from 2027. It discusses judging the robot by physical trial data and does not mention approving a simulator.
- https://jobs.generalcatalyst.com/companies/luma-ai/jobs/88000539-simulation-researcher-engineer: Luma AI job posted 29 Jul 2026, now closed: build an in-house evaluation harness showing whether its world model is good enough to train robots on.
- https://jobs.thrivecap.com/companies/xdof/jobs/100154967-member-of-technical-staff-evaluations: xDOF job posted 18 Nov 2026 at $180k-300k a year. Includes measuring how well simulation predicts real-world performance. xDOF sells robot data and offers evaluation to partners alongside it.
- https://www.ycombinator.com/companies/one-robot/jobs/LDM2P6d-founding-machine-learning-eval-layer: One Robot (YC Winter 2026, team of 2) advertises $150k-275k for its evaluation layer. The product finds where a customer's robot policy fails; trust in the simulator is part of its own product, not a separate item for sale.
- https://jobs.lever.co/ifm-us/aeccf81c-6995-40b4-8e8d-8a8589590dd7: Institute of Foundation Models is hiring a research scientist for world-model evaluation and safety, including action-conditioned world-model tests. Another example of the work being done by staff.
- https://www.1x.tech/discover/1x-world-model: 1X says evaluation is the practical problem its own world model solves, and that small changes in background or lighting can degrade a robot model within days. Shows real pain, handled in-house.
- https://wayve.ai/thinking/gaia-3/: Wayve reports its own correlation studies between GAIA-3 and on-road experiments, and says validation of the tool continues through a UK government grant-funded project, DriveSafeSim.
- https://www.automotiveworld.com/news/wayve-unveils-gaia-3-for-autonomous-driving-tests/: 2 Dec 2025 article confirming Wayve works with Warwick Manufacturing Group on DriveSafeSim, a UK government-funded project to validate generative world models for safety evaluation. No budget given.
- https://paralleldomain.com/product/pd-replica: Every reconstruction ships with a report comparing geometry, appearance and labels with the real recording. The check comes with the product. No price shown.
- https://github.com/nvidia-cosmos/cosmos-evaluator: Free Apache 2.0 tool with four checks on generated video and support for custom checks. The page showed 62 stars and 17 forks, a weak sign of wide use.
- https://www.calcalistech.com/ctechnews/article/hjjj7b6vzx: 8 Jan 2026. Foretellix cut 29 people, about 18% of staff, after raising $135 million in total. The company cited efficiency and AI tools and claimed continued growth.
- https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html: AWS lists RoboMaker as fully shut down with support ending 10 September 2025. Gives no reason.
- https://nvidianews.nvidia.com/news/nvidia-announces-halos-for-robotics-the-industrys-first-full-stack-safety-system-for-physical-ai: 22 Jun 2026. NVIDIA's accredited inspection lab prepares robot makers for certification by TÜV SÜD, UL and others. Agility's work there covers safety software, AI components and cybersecurity against named standards; checking a world model is not mentioned in the part I read.
- https://engrxiv.org/preprint/view/7948: Abstract by a Panasonic author, 16 Aug 2026, calling for site-level evidence about the whole deployed robot system. Supports a need for site evidence, but the object is the deployed system, not the world model. No purchase intent.
