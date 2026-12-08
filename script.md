# Presentation script (8 minutes)

About 1,050 words, roughly 130 words per minute. Running times are cumulative.

---

## Title slide (0:00–0:15)

Hi everyone. I'm Chenghao. This project is the fourth AI agent I've built this semester. I'll spend a few minutes on all four, because Project 4 is built on the other three.

## Slide 1. Four agents, one design (0:15–0:50)

The four agents are:
- **dr-agent** for dimension reduction,
- **genagent** for generative modeling,
- **mmrl** for multimodal representation learning,
- **bioagent**, this project, which decides the whole analysis strategy from a dataset and an objective.

All four are Claude Code plugins with Claude Opus as the decision maker. Each run is one command, headless, with no human input after launch. Project 4 reuses the toolkits from the first three as 69 tools.

## Slide 2. Shared architecture (0:50–1:40)

All four share the same architecture. The language model makes the decisions, and a Python toolkit does all the computing. The toolkit has no language-model code in it.

That split gives four guarantees:
- **Locked core.** The agent chooses and wires methods but cannot write model code, so every number comes from tested code.
- **Registered plan.** Candidates, baselines and margins are fixed before any results exist, and a validator refuses bad plans.
- **Evidence-cited decisions.** Every decision is logged with evidence keys that must point to values the run actually computed.
- **Replay.** The run directory is the only state, so we can re-run the computation without the model.

## Slide 3. dr-agent (1:40–2:25)

Project 1 does dimension reduction on unseen data. It profiles the data, then nominates each method or rejects it with a reason. It tunes the dimension for each candidate and always includes PCA baselines.

The key idea: the winner is the *smallest* dimension within a margin of the best score. It also reports a "path of winners", which says how much one extra dimension is worth. On PBMC3k, 83-dimensional PCA scored best, but Isomap with 7 dimensions wins once a dimension costs more than 0.002 of score.

The lesson: the best answer isn't always the top score. The agent prefers the simplest result that's as good.

## Slide 4. genagent (2:25–3:10)

Project 2 is generative modeling. It turns the objective into generation, class balancing, or representation, and picks models from different families.

One check on the slide is the **memorisation probe**. It asks whether the model is just copying its training data. For each generated sample, it measures how close the sample is to its nearest training example. If generated samples sit much closer to training examples than real samples normally sit to each other, they are near-copies, and that class gets flagged.

Two moments stood out:
- **PathMNIST.** The top-ranked diffusion model failed the memorisation probe on four classes. The agent refused it. Its hypothesis was that strong guidance pushes samples toward training prototypes, so it retrained with lower guidance, and recall went from 0.55 to 0.82. Recall here measures how much of the real data's variety the generated images cover, so they covered about half before and over 80% after. Realism stayed the same. The cost was that fewer samples clearly looked like their intended class.
- **PBMC3k.** There were only nine megakaryocytes in training. Filling that class to 300 cells would have made it 97% synthetic, so the agent capped the synthetic-to-real ratio at 5 to 1, which means at most 45 synthetic megakaryocytes. It then compared models with a **per-class probe**: 200 samples generated for each cell type, checked one class at a time. Overall, two of the models looked fine. But almost none of their megakaryocytes looked like megakaryocytes. Only latent-diffusion scVI got that class right, so it was selected.

The lesson: the agent reasons beyond the ranking score.

## Slide 5. mmrl (3:10–3:55)

Project 3 learns joint representations of two modalities. Each candidate is a three-step pipeline: preprocessing, then a **stage method** that compresses each modality separately, then a **fusion** method that combines them. Candidates are always compared with baselines and single-modality arms.

- **PBMC Multiome.** The agent dropped the ATAC component that tracks sequencing depth. Learned alignment with VICReg, not simple concatenation, gave the gain.
- **ROCO.** Nothing beat zero-shot BiomedCLIP. Fine-tuning overfit, and the agent diagnosed that and reported it.

The lesson: refine with hypotheses, and report failed ones as findings.

## Slide 6. bioagent pipeline (3:55–5:00)

Now Project 4. One command takes a dataset and an objective.

1. `init` profiles the data and runs deterministic **challenge detectors**.
2. The agent maps the objective onto a fixed set of goals.
3. The registry lists the tools that fit this data.
4. The agent writes a plan, which is validated and locked.
5. Execute runs the steps.
6. The agent may revise once.
7. It writes the report.

What's new compared with the earlier agents:
- Every detected challenge must be addressed or dismissed in the plan.
- Choices are **comparisons** against the simplest baseline. A challenger must win most metrics by more than 0.02, otherwise the baseline stays.
- Success criteria are set **before** execution.
- Reference labels only audit results, except in prediction tasks.
- The narrative can cite numbers only as evidence tokens. If the model types a number directly, the renderer rejects it.

## Slide 7. Challenges (5:00–5:50)

Here are the challenges the agent found on its own.

- **PBMC.** Extreme sparsity, so it used PCA for RNA and LSI for ATAC. The first ATAC component correlated 0.91 with sequencing depth, so it dropped it.
- **ROCO.** The imaging modality is named in 63% of the captions. Predicting modality from captions would just be keyword matching, so it predicted from images only. It also flagged that BiomedCLIP was pretrained on the same source and audited near-duplicates.

Same command, model and budget, but very different plans: 39 steps against 19, with different primary goals.

## Slide 8. Results (5:50–6:50)

- **PBMC** (14 minutes, about two dollars). WNN beat the RNA-only baseline on label-free metrics. There were 17 populations with ARI 0.72, and annotation matched the reference lineage 99.6% of the time. It honestly reported the one failed criterion: WNN did not beat RNA-only on the reference labels, which are themselves RNA-derived.
- **ROCO** (about nine minutes). The frozen BiomedCLIP baseline was kept, with test recall at 10 of 0.92 against near zero for shuffled captions. Modality from images alone reached macro-F1 0.92, and swapped captions were detected with AUROC 0.995.

Keeping the baseline is a finding, not a failure. It matches what mmrl found in Project 3.

## Slide 9. What changed (6:50–7:25)

Each row of the table shows what that agent added on top of the ones before it. The features accumulate, so later agents keep everything above them. Looking across the four, each one moved more checks from the prompt into code:
- dr-agent introduced the locked toolbox and evidence-cited decisions.
- genagent added objective interpretation and refinement.
- mmrl added required baselines.
- bioagent added challenge detectors, typed tools, margin-based comparisons, pre-registered criteria and evidence tokens.

The model keeps the judgment, and the toolkit enforces the rules.

## Slide 10. Strengths and limitations (7:25–8:00)

**Strengths:** the strategy adapts to the data, the decisions are constrained and auditable, and a run costs two to three dollars.

**Limitations:**
- The model's choices aren't deterministic, and each run uses one seed.
- Defaults matter. On ROCO the contrastive heads never left their starting point, so alignment was only partly tested. I've since fixed the agent's guidance for that case.
- The agents were developed on the same datasets they were shown on.

Thank you.

---

**If short on time:** shorten slides 3–5 to one sentence each, i.e. the lesson line.
**Likely questions:**
- *What is the memorisation probe, exactly?* For 200 generated samples per class, the distance to the closest training record is compared with typical real-to-real distances. The score is the fraction of those 200 samples that are near-copies. A class is flagged above 0.15, i.e. more than 30 of 200. The threshold is a heuristic, not calibrated. After refinement, lymphocytes were still flagged at 0.16 (32 of 200).
- *What does "recall" mean for generated data?* It is the fraction of real samples that have a generated sample nearby, measured with k-nearest-neighbour neighbourhoods in a feature space. Its partner, precision, is the fraction of generated samples that look real. On PathMNIST, precision stayed about the same (0.53 to 0.52) while recall rose from 0.55 to 0.82. The trade-off was class consistency, which fell from 0.95 to 0.71.
- *How was the cap set?* The cap limits synthetic cells to r per real training cell in each class. The agent recommended r = 3 and asked with a planning-time multiple-choice question; I chose 5. That meant at most 45 synthetic megakaryocytes (from 9 real) and 110 dendritic cells (from 22 real), 790 synthetic cells in total.
- *What is a stage method?* In mmrl, it is the step that reduces one modality, on its own, to a low-dimensional embedding before fusion. Options were linear (PCA, LSI), contrastive dimension reduction (cPCA, PCPCA, CLVM), supervised (SIR, SAVE, PLS, sparse PCA, NCA), self-supervised (SimCLR, MoCo, BYOL, SimSiam, MAE) and graph autoencoders (GCN, GAT). In both real runs the stage methods were PCA for RNA and LSI for ATAC; the differences between candidates came from fusion. The other stage families were tested only on synthetic data.
- *Isn't cPCA already a fusion method?* No. Its "contrastive" means something else. cPCA works on one modality whose samples are split into foreground and background groups, e.g. treated vs control cells on the same genes. It finds directions with high variance in the foreground but low variance in the background. Fusion methods like CLIP-style InfoNCE take two modalities of the same samples and contrast matching against non-matching pairs. So cPCA is a stage method, and it needs a foreground/background column, which neither real dataset had.
- *Why not fuse first, then apply a stage method?* We allow it: early fusion, i.e. standardise and concatenate both modalities, then run one stage method, is a candidate type. Usually it works worse, for three reasons:
  - **One modality dominates.** RNA (36,601 genes, counts) and ATAC (101,190 peaks, near-binary) differ in size, scale and type, so the modality with more features or more variance takes over.
  - **Each modality needs its own reduction.** PCA suits RNA; TF-IDF/LSI suits ATAC, with the depth component dropped.
  - **Fusing first rules out the best fusion methods.** Before any stage method, the only fusion possible is concatenation. The alignment methods (CCA, CLIP-style InfoNCE, VICReg) need each cell's RNA and ATAC as two separate inputs, so they can learn which patterns match. Once the modalities are merged into one matrix, no later step can compare them. Fuse-first therefore leaves only concatenation, which was the weakest option.

  The evidence: in Project 3, concatenation fell below RNA alone on test, while VICReg alignment gave ARI +0.089. In Project 4, WNN beat concatenation on PBMC.
- *How do you show that two modalities beat one?* Every candidate gets the same test on the same cells and splits, with the single-modality version as the baseline. In Project 4 on PBMC there were five candidates: RNA-only (baseline), ATAC-only, concatenation, WNN and a multimodal VAE.
  1. Each candidate becomes a kNN graph.
  2. Each graph is scored with three label-free metrics:
     - **Stability:** re-cluster 80% subsamples and compare with the full clustering by ARI. RNA-only 0.82, WNN 0.90.
     - **Balanced modality agreement:** overlap of each cell's neighbours with its neighbours in the RNA-only graph and in the ATAC-only graph, taking the worse of the two. A one-modality graph agrees with itself but not with the other modality, so it scores low. RNA-only 0.03, WNN 0.17.
     - **Held-out modality prediction:** predict each cell's RNA and ATAC profiles from its neighbours' average, leaving the cell itself out, and average the R² over both. RNA-only 0.44, WNN 0.55.
  3. A challenger replaces the baseline only if it wins most metrics by more than 0.02. WNN won all three.
  4. Reference labels are checked separately, in a pre-registered criterion, not used for selection. WNN ARI 0.72 vs RNA-only 0.74, so that criterion failed. The labels are RNA-derived, which favours RNA-only.

  Project 3 did the same with shared downstream tasks: k-means ARI, a classifier and retrieval, selection on validation, a margin of 0.03, and one test pass. That is how VICReg showed +0.089 ARI over RNA alone, while concatenation fell below RNA alone.
- *What is ARI?* The Adjusted Rand Index measures how well two groupings of the same cells agree, usually clusters vs reference labels. It looks at every pair of cells and asks whether both groupings agree: same group in both, or different groups in both. Then it corrects for the agreement random grouping would give. 1 is perfect, 0 is random, and it does not need the same number of groups (17 clusters vs 19 cell types is fine). In this talk:
  - PBMC clusters vs reference cell types: 0.72.
  - Stability, comparing subsample clusters with full-data clusters, no labels involved: WNN 0.90.
  - Project 3: VICReg +0.089 over RNA alone.
- *What is R@1?* Recall at 1: the fraction of queries where the correct match is ranked first. For each test image, all 1,000 test captions are ranked by similarity, and we check whether the image's own caption comes first. The same is done from captions to images, and Project 3 averaged the two directions.
  - BiomedCLIP 0.564: the exact caption came first 56% of the time, out of 1,000.
  - OpenCLIP 0.053; random guessing 0.001.
  - R@K counts a hit anywhere in the top K. Project 4 reports R@10: test 0.917.
  - R@1 understates quality: only the original pair counts, so an equally good caption for the same image still counts as a miss.
- *What is the ladder on the ROCO side of slide 5?* Three levels of using a pretrained image–text model, from cheapest to most expensive. Every level uses the same pretrained BiomedCLIP. The levels differ only in how much extra training on ROCO happens afterwards. OpenCLIP is a different pretrained model and was compared at level 1 only.
  1. **Zero-shot (train nothing).** Use BiomedCLIP as is: images and captions become vectors, and retrieval matches them by similarity. General-purpose OpenCLIP was run too, to test whether a medical model matters.
  2. **Projection heads (train a small add-on).** BiomedCLIP stays frozen; a small trainable network on top of each tower is trained on ROCO pairs.
  3. **Fine-tuning (train part of the model).** The last two transformer blocks of both towers are retrained on ROCO: 29.6 million parameters and 45% of the time budget.

  Each level must beat the one below it to justify its cost. None did. Zero-shot BiomedCLIP reached R@1 0.564, against 0.053 for OpenCLIP. Fine-tuning overfit: validation loss was best after one epoch, then rose. The heads lost information: validation loss 1.45 vs 0.59 for the pretrained model. One fix for each, gentler fine-tuning and wider heads, still did not beat zero-shot, so the simplest level was selected. Project 4 later reached the same conclusion.
- *What happens in the first two steps on slide 6 (challenges vs goals)?* Short answer: first, code profiles the data and flags what makes it hard; then the agent turns the user's question into standard goals; the plan must serve every goal and answer every challenge.
  1. **`init`: profile and challenges (about the data, done by code).** The profile records each modality's type, size, sparsity and missingness, plus labels, batches and pairing. Fixed rules then check profile values against thresholds. Each challenge records its evidence, a severity and suggested remedies. Examples: RNA 94.8% zeros (PBMC, high sparsity); the first ATAC component tracks depth with |r| 0.91 (depth confound); modality named in 63% of ROCO captions (label leakage). Challenges don't depend on the objective.
  2. **Goals: objective → goal vocabulary (about the question, done by the agent).** The language model maps the free-text objective onto a fixed list: structure discovery, integration, cross-modal relation, prediction, differential characterization, atypicality, controlled synthesis. Each goal gets a task and a role. ROCO: retrieval primary; clustering, topic characterization, modality classification and pair discordance secondary. The fixed vocabulary lets the registry offer the right tools and the validator check that every goal has steps and criteria.
  3. **How they meet.** Goals decide *what* to analyse; challenges decide *how* to do it safely. Example: the leakage challenge forces modality prediction from images only. Every challenge must be addressed (naming steps) or dismissed (with a reason), or the validator rejects the plan.
- *What does "validated, locked" mean on slide 6?* Short answer: the plan is checked by code before it runs, and once it runs it's frozen. The agent can revise it only once, and the report shows what changed.
  - **Validated.** The agent writes the plan as JSON; `bioagent plan` checks it and rejects it with a list of errors if any rule is broken, and the agent fixes and resubmits. Checks:
    - every goal is in the vocabulary and served by a step or comparison;
    - every challenge is addressed or dismissed with an explanation;
    - each tool exists, passed its smoke test and fits the data;
    - wiring is type-correct (e.g. no embedding where a graph is expected);
    - no unknown parameters;
    - no label-reading tools or evaluators outside prediction;
    - agent code is glue only, never models;
    - comparisons have a baseline among the candidates, a margin and a direction per metric;
    - criteria have a valid operator, target and evidence key.
  - **Locked.** The plan is saved with a timestamp. Before anything runs, the agent can still resubmit. Once any step has run, a new plan is refused ("the plan is locked… use `revise`"). This is pre-registration: the agent can't move targets, drop candidates or add metrics after seeing results.
  - **The one exception.** `revise` allows one change after execution, with a rationale and the criterion that triggered it. It is validated like the original, and the report shows original and revised results.
- *How are candidates compared with each other, not just with the baseline?* Short answer: each candidate is scored against the baseline. Among those that clearly beat it, the one with the most wins is selected, and on a tie the one with the largest average improvement.
  1. **Each challenger vs the baseline.** Per metric: a win if better by more than the margin (0.02), a loss if worse by more than the margin, otherwise a tie. A challenger qualifies with a majority of wins and more wins than losses.
  2. **Among qualifiers:** most wins; on a tie, the largest average improvement over the baseline. If none qualifies, the baseline is kept.
  - **PBMC example** (baseline RNA-only: stability 0.821, agreement 0.033, held-out R² 0.443):
    - ATAC-only: 1 win, 1 loss, does not qualify.
    - Multimodal VAE: 2 losses, does not qualify.
    - Concatenation and WNN: 3 wins each, both qualify.
    - The tie is broken by average improvement: WNN +0.109 vs concatenation +0.061, so WNN is selected.
  - **Limitation:** challengers are not compared head-to-head with a margin, so a tiny difference could decide between two qualifiers. Here WNN also beat concatenation by more than 0.02 on every metric, but the code does not check that.
- *What does "pre-registered criteria vs chance, null, baseline or floor" mean?* Short answer: before running, the agent writes down pass/fail tests comparing each key result with random guessing, a scrambled control, the simple default, or a minimum standard, so it can't adjust the bar after seeing the results.
  - **A criterion** is one inequality, metric op target, e.g. `rtest.mean_r10 > 0.11`. After execution it is marked pass, weak (close but short) or fail.
  - **Pre-registered:** written into the plan before anything runs, then locked.
  - **Chance** (better than guessing?): ROCO test R@10 0.917 > random 0.01 + 0.1. Pass.
  - **Null** (is the signal real?): ROCO R@10 vs shuffled captions (0.0075 + 0.1), pass. PBMC peak–gene links: median r 0.89 vs a null from other chromosomes, pass.
  - **Baseline** (was the method worth it?): ROCO alignment vs frozen (0.934 vs 0.954 target), weak. PBMC WNN vs RNA-only on labels (0.722 vs 0.761), fail. Flow scorer vs kNN (0.95 vs 0.71), pass.
  - **Floor** (good enough to use?): PBMC ARI 0.72 ≥ 0.5; ROCO balanced accuracy 0.967 ≥ 0.7. Pass.
  - A result can pass one kind and fail another, and the report shows the failures too.
- *What is a null?* The same analysis run on data where the relationship being tested has been deliberately broken, with everything else unchanged. Like a placebo in a drug trial, it shows the score you'd get without a real effect.
  - **PBMC peak–gene links.** B-cell peaks and B-cell genes correlate just because both follow cell type, even without regulation. The null uses accessibility-matched peaks on other chromosomes, too far away to regulate the gene. Real nearby peaks: median r 0.89. Null: −0.04. So the links are more than shared cell type.
  - **ROCO shuffled captions.** Captions are shuffled among images and scored as if they were true pairs: R@10 0.0075, vs 0.917 for the real pairs.
  - **Null vs chance.** Chance is a formula (10 of 1,000 = 0.01). A null actually re-runs the analysis, so it captures effects the formula misses, like cell-type co-variation. On PBMC there is no simple chance formula, so the null is the fair comparison.
- *What does "labels audit-only outside prediction tasks; test split scored once" mean?* Short answer: labels can judge the result but not choose it, except when predicting labels is the task; and the test data is used once, on the final choice, so the reported score isn't inflated by selection. Both rules follow one principle: the data used to make a choice can't also be used to judge it.
  - **Labels audit-only.** Reference labels (PBMC `cell_type`, ROCO `imaging_modality`) may only report agreement *after* a result is chosen, never choose a method, parameter or winner, except in prediction tasks, where they are the target. On ROCO, the modality classifier trained on training-split labels, and a label-using comparison chose its features on validation. The validator rejects label-based selection elsewhere.
  - **Why not choose by label agreement?**
    1. In real use there usually are no labels; that's why you cluster. A procedure that needs labels to choose wouldn't work where it's meant to.
    2. If labels choose, the reported agreement becomes the best of several tries on the same labels, so it's inflated, like studying the exam answers and then being graded on that exam.
    3. Labels carry biases. PBMC labels are mostly RNA-derived, so choosing by them would favour RNA-only (ARI 0.74 vs 0.72) for resembling how the labels were made; label-free metrics clearly favoured WNN.
  - **Test split scored once.** Train fits models, validation chooses, test measures the chosen method once at the end.
  - **Why once (the winner's curse).** Five equally good methods (true 0.90) score 0.89, 0.91, 0.88, 0.92, 0.90 on one test set by luck. Picking and reporting the best gives 0.92, and that 0.02 is luck that won't repeat. Choosing on validation puts the luck into the validation score; the untouched test set then gives an honest estimate. That's the pattern in the runs: ROCO R@10 validation 0.934 → test 0.917; macro-F1 0.941 → 0.920. The small drop shows the rule working.
- *What are evidence tokens?* Short answer: the agent never types numbers into the report; it cites them by name, and the toolkit fills in the real values, so every number traces back to the computation.
  - Every computed number has a name (an **evidence key**), e.g. `rtest.mean_r10`, `cmp.retr.frozen.mean_r10`, `profile.n_samples`.
  - In the narrative the agent writes `[[rtest.mean_r10]]` instead of "0.917", and the renderer substitutes the value. Real example: "frozen BiomedCLIP reached mean R@10 `[[rtest.mean_r10]]`, against `[[rtest.null_mean_r10]]` for a shuffled-caption null" becomes "… 0.917, against 0.0075 …".
  - The renderer refuses the report if a token doesn't resolve, or if a decimal or percentage is typed directly. Plain counts are fine. `|pct` formats a value as a percentage.
  - Why: language models can misremember, round or mix up numbers (e.g. quote a validation score as a test score). The model chooses *which* number to cite; the toolkit supplies *the value*.
  - Scope: tokens guarantee the numbers, not the wording around them.
- *What does "8/9 criteria" on slide 8 mean?* Short answer: the agent set nine pass/fail tests before running; eight passed, and the one that failed (WNN beating RNA-only on RNA-derived labels) is reported as a finding. The nine PBMC criteria:
  1. Clusters vs reference cell types: ARI 0.72 ≥ 0.5 (floor), pass.
  2. WNN beats ATAC-only on labels: 0.722 > 0.711 (baseline), pass.
  3. **WNN beats RNA-only on labels: 0.722 vs target 0.761 (baseline), fail.**
  4. WNN neighbourhoods agree with both modalities better than RNA-only: 0.172 > 0.053 (baseline, label-free), pass.
  5. Marker annotation matches reference lineage: 99.6% ≥ 80% (floor), pass.
  6. Peak–gene correlations beat the other-chromosome null: median r 0.89 (null), pass.
  7. Significant links mostly positive: 100% ≥ 70% (floor), pass.
  8. Flow scorer beats kNN at detecting synthetic odd cells: AUROC 0.95 > 0.71 (baseline), pass.
  9. Contrastive space detects swapped pairs: AUROC 0.99 ≥ 0.8 (floor), pass.

  The failure was flagged in advance as a "hard test": the labels are mostly RNA-derived, which favours RNA-only. Combining modalities did help on the label-free measures. ROCO had 8 criteria: 7 passed, and 1 was weak (alignment beats frozen BiomedCLIP: close, but short of the target).
- *On slide 9, "added" compared with what?* Compared with the agents in the rows above. dr-agent is first, so its row is what it started with; each later row lists only what was new, and earlier features carry forward (e.g. bioagent keeps dr-agent's locked toolbox). A more precise header would be "New in this agent". Caveat if pressed: a few items sit on the wrong row. Compulsory baselines, margins and resumable headless runs already existed in dr-agent. Genuinely new in bioagent are the challenge detectors, the goal vocabulary, the typed registry of 69 tools, pre-registered pass/fail criteria, label-audit enforcement, evidence tokens in the report and the majority-of-metrics win rule.
- *What is the per-class probe?* For each class, 200 samples are generated and checked on their own: class consistency (does a classifier trained on real cells recognise them as that class?) and memorisation. Averages hide rare classes: scANVI and the CVAE scored 0.75 and 0.72 overall, but 0.01 on megakaryocytes, against 0.99 for latent-diffusion scVI.
- *Why not let the model write code?* Then numbers can't be trusted or replayed. Custom code is limited to data adapters and figures.
- *How do you know the agent isn't overfitting to these datasets?* We don't fully know. It's listed as a limitation, and an unseen dataset would be the real test.
- *Why did extra training (alignment, heads, fine-tuning) not help on ROCO?* Short answer: BiomedCLIP was pretrained on the same source ROCO comes from, so it's already well aligned, and 6,000 pairs are too few to improve it without overfitting. In detail:
  1. **BiomedCLIP has probably already seen this data.** It was pretrained on about 15 million PubMed Central figure–caption pairs, and ROCO is built from PubMed Central figures. Zero-shot it already had a low validation loss (0.59) and R@10 0.93, so there was little room left.
  2. **6,000 pairs are too few.** Fine-tuning changed 29.6 million parameters and started memorising. In Project 3, validation loss was best after one epoch (0.592) and then rose to 0.737 while training loss kept falling. In Project 4, the contrastive heads' training loss fell to 0.41 while validation loss never improved.
  3. **Project 3's heads started from scratch.** As a new 256-dimensional layer they had to relearn the alignment and ended up worse (validation loss 1.45 vs 0.59). Project 4's heads start at the pretrained alignment, so they can't do worse, but still couldn't do better. In Project 4, CCA was also tested and was worse than frozen (R@10 0.89 vs 0.93).
  4. **Possibly also (a hypothesis):** many remaining misses are near-misses (the top hit had the right modality 98.5% of the time), often with generic captions that fit many images. More training can't fix those.

  What would settle it: testing on radiology data BiomedCLIP never saw, such as hospital reports. Neither project did that, so reason 1 is the most likely explanation, not a proven one.
