# CMSC 848A Final Project


**Authors:** Samuel Miller, Alexei Chen, Yi Wen


**Paper reproduced and tested:** [Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation](https://aclanthology.org/2025.emnlp-main.606/) (Ki et al., EMNLP 2025)


## Background & Motivation


### Prior Work


The paper we are reproducing in the project is *Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation* [1]. This paper aims to evaluate how different types of AI-powered feedback mechanisms help humans assess machine translation quality. The authors use four different AI-powered feedback mechanisms:


1. Error Highlighting
2. LLM Explanation
3. Backtranslation
4. Q&A Tables


Each of these mechanisms are situated within a realistic Machine Translation (MT) scenario, where monolingual English speakers decide whether it is safe to share a machine translated sentence containing potentially important/sensitive information.


In the study, participants are asked to independently judge if a machine translated sentence is shareable, then are provided AI feedback, and asked if they still wish to keep their answer the same. The data is collected, and the authors run three main comparisons among the feedback mechanisms to discern how participants fared:


1. The first comparison the authors present is using Decision Accuracy, essentially checking how often participants made the correct decision in each treatment condition, yielding eight measures to compare: independent and AI-assisted assessment accuracy per feedback mechanism.
2. The second comparison the authors present uses what they call Confidence Weighted Accuracy. Alongside each judgement, participants were asked to rate how confident they felt. Essentially, the same comparison is run again, except instead of a simple accuracy measure, scores are weighted against confidence.
3. The third main comparison the authors present measures appropriate reliance on the AI feedback mechanism. For each feedback mechanism, the switch percentage is calculated (i.e. how often trusting/disbelieving the feedback led to (in)appropriate reliance by choosing to either switch the shareability judgment or keep it as is).


The authors generally found that the implicit feedback mechanisms (Backtranslation and Q&A Tables) yielded higher accuracies and were perceived as more helpful than the explicit mechanisms (Error Highlighting and LLM Explanation).


### Our Contributions


We seek to first replicate the previous findings, and then test if they still hold under simulated stress. In a real-world scenario, there is likely to be more factors that can influence human decision making than there are in a controlled experiment. AI-mediated interpretation in the medical field, for example, is rife with opportunities for misunderstandings [2]. We also know that language barriers can be a significant source of stress for both medical practitioners and patients [3]. It stands to reason that the effects of this stress should be taken into account when evaluating human behavioral patterns when using AI feedback to help assess shareability in the experiment run by Ki et al.


To that end, we aim to test this by rerunning the original experiment run by the authors, adding in a time limit treatment condition to simulate stress among participants. It has been shown by Almazrouei et al. that for general reasoning and mathematical questions, introducing a time limit increases participants' reported anxiety and stress, and is a reasonable way to simulate stress in an online study [4].




## Experimental Design & Methodology


Our experimental design is almost exactly the same as the original paper, with four key modifications:
1. We split the participants into two groups, those who have a time limit, and those who do not. Participants assigned to the time limit group receive a modified experimental scenario, where they are instructed that they are on a time crunch and that it is vital that they provide responses quickly.
2. Due to our initial expectations to have a lower number of participants, we modify the original between-subjects design to be within-subjects. Rather than have each participant be assigned one feedback mechanism, we use a balanced latin square so that each participant sees each treatment the same amount of times, and each question is paired with each AI feedback mechanism equally across participants.
3. Due to participant-related constraints, we pick eight sentence pairs from the dataset used in the original paper to keep our study short.
4. Instead of their self-hosted platform, we run our study on the UMD Qualtrics system to allow for ease of collecting data.


A copy of our survey can be found in `survey.qsf`. A word document containing all the questions we asked participants can be found in `survey.docx`, and a visual representation of our survey flow and randomization scheme can be found in `survey_flow.pdf`.


### Hypotheses


1. The results of the original study will be upheld
2. The addition of stress will cause participants to make more errors.
3. The addition of stress will cause participants to have more reliance on feedback mechanisms that have lower mental burden to use.


### Data


The eight sentences and translations we used were sampled from the data used in the original study. We generated our own Error Highlighting and LLM explanations by prompting Sonnet 5. We used Google Translate to generate the backtranslations. Lastly, we somewhat crudely recreated the AskQE framework to generate Q&A Tables using separate instances of prompting Sonnet 5. The full dataset we used in the survey is collected into `curated_translations_and_feedback.csv`.


## Results


We elicited responses from 24 participants (15 in the time-unlimited group and 9 in the time-limited group; 14 and 9 respectively provided complete paired responses used in the significance tests). The raw results from the survey can be found in `full_survey_results.csv`. The code used to calculate and generate the results can be found in `stats.ipynb`.


### Decision Accuracy


The results for decision accuracy are shown below. Accuracy is the share of all individual judgments that matched the gold label, pooled across the eight sentences. Asterisks mark AI-assisted gains that are significant under a paired t-test (* p < 0.05; see [Statistical Significance](#statistical-significance)). We note four key takeaways from these results:
1. Unlike in the original paper, we do not observe that the independent assessments across treatments are contained within a reasonable margin, at least without a time limit (0.46 to 0.79). Our best explanation for this is that we simply did not elicit enough responses to have robust results.
2. With the exception of Error Highlighting in the time-limited condition, AI assistance generally resulted in improved decision accuracy.
3. Unlike the original paper, LLM Explanations yielded the highest AI-assisted accuracy in both conditions (0.89 without a time limit, 0.83 with a time limit), ahead of Backtranslation (0.79 and 0.76). Under a time limit, LLM Explanations also produced the largest gain (0.56 → 0.83), the only significant change in decision accuracy.
4. There does not seem to be much difference between the time-unlimitied and time-limited results, apart from Error Highlighting, whose accuracy dropped after assistance under a time limit (0.63 → 0.50).


<!-- ![Decision Accuracy - No Time Limit](charts/dec_acc_none.png){width=50%}
![Decision Accuracy - 60 Seconds](charts/dec_acc_60.png){width=50%} -->


<img src="charts/dec_acc_none.png" alt="Decision Accuracy - No Time Limit" width="50%"><img src="charts/dec_acc_60.png" alt="Decision Accuracy - 60 Seconds" width="50%">


### Confidence Weighted Accuracy


The results for confidence weighted accuracy are shown below. For each response, we score +confidence/5 if the decision was correct and −confidence/5 if it was incorrect, so scores range from −1 to 1 (computed as (2 × accuracy − 1) × confidence / 5). Asterisks mark AI-assisted gains that are significant under a paired t-test (* p < 0.05; see [Statistical Significance](#statistical-significance)). We note four key takeaways from these results:
1. As with decision accuracy, we do not observe that the independent assessments across treatments are contained within a reasonable margin (0.03 to 0.33 without a time limit, 0.04 to 0.35 with a time limit).
2. When accounting for confidence, we find that AI assistance improved accuracy for every mechanism, with the notable exception of Error Highlighting under a time limit, where the score fell below zero (0.07 → −0.06). Without a time limit, the gains for Error Highlighting, Backtranslation and QA Tables were significant.
3. LLM Explanations yielded the highest AI-assisted score in both conditions (0.51 and 0.50). Without a time limit, Backtranslation produced a larger gain than LLM Explanations (+0.32 vs. +0.18), but under a time limit the pattern reversed (+0.09 vs. +0.34), and LLM Explanations were the only mechanism with a significant gain.
4. The time limit appears to hurt Error Highlighting and Backtranslation the most, while LLM Explanations held up well. This may very well be from a number of responses that is less than sufficient for this analysis.


<img src="charts/cwa_none.png" alt="Confidence Weighted Accuracy - No Time Limit" width="50%"><img src="charts/cwa_60.png" alt="Confidence Weighted Accuracy - 60 Seconds" width="50%">


### Switch Percentage


The results for switch percentage are shown below. We note three key takeaways from these results:
1. LLM Explanations generally yielded better reliance patterns
2. Participants showed poorer reliance patterns in the time-limited conditions for every mechanism except QA Tables, possibly indicating that the simulated stress did impact their decision making negatively. The drop was largest for Error Highlighting, where appropriate reliance fell from 70% to 56%.
3. Underreliance on the AI feedback was larger in the time-limited condition for LLM Explanations (3% → 17%) and Backtranslation (7% → 17%), indicating that the simulated stress caused participants to be less likely to accept AI recommendations. Underreliance stayed roughly the same for Error Highlighting and slightly decreased for QA Tables.


<img src="charts/switch_none.png" alt="Switch Percentage Breakdown - No Time Limit" width="50%"><img src="charts/switch_60.png" alt="Switch Percentage Breakdown - 60 Seconds" width="50%">


### Statistical Significance


To test whether AI assistance changed participants' judgments, we ran two-sided paired t-tests comparing each participant's independent and AI-assisted response to the same sentence, separately for each feedback mechanism and time-limit condition. Confidence weighted accuracy is computed as described above. The results that reached significance (p < 0.05) are shown below:


| Condition | Mechanism | Metric | Independent | AI-assisted | p |
|---|---|---|---|---|---|
| No time limit | Error Highlighting | Confidence Weighted Accuracy | 0.079 | 0.329 | 0.038 |
| No time limit | Backtranslation | Confidence Weighted Accuracy | 0.150 | 0.471 | 0.048 |
| No time limit | QA Table | Confidence Weighted Accuracy | 0.030 | 0.319 | 0.040 |
| 60 seconds | LLM Explanation | Decision Accuracy | 0.556 | 0.833 | 0.020 |
| 60 seconds | LLM Explanation | Confidence Weighted Accuracy | 0.156 | 0.500 | 0.033 |


No other comparison reached significance; the decision accuracy gain for Error Highlighting without a time limit came close (p = 0.057). These tests treat each participant's two responses per mechanism as independent pairs and are not corrected for multiple comparisons (16 tests), so they should be read as exploratory. Under a Bonferroni correction, none would remain significant.


### Post Survey


As in the original work, we ran a brief post-survey to gather participant feedback. The results are shown below. We note three key takeaways from these results:
1. Participants by and large found backtranslation to be the most helpful, have the least mental burden, and are most likely to choose to use that method in the future. This is despite the fact that the actual benefits of doing so don't seem to bear out in our findings.
2. We found very little difference between the time-unlimited and time-limited treatment groups, indicating that our method of stress simulation did not much impact their perceived use of these tools. If anything, participants in the time-limited group reported slightly lower mental burden for every mechanism.
3. We found a negligible effect that stress induced participants to favor LLM explanations over QA Tables


Five participants elected to provide a brief qualitative response to further explain their decisions for the helpfulness rating. Most of these participants complained that the mechanisms other than Backtranslation, especially Error Highlighting, felt nearly useless to them, as they felt it did not give them much additional information that was useful in decision making. One participant, however, found error detection and highlighting helpful, alongside comparison-based mechanisms.


#### Mental Burden


*Question text: How much mental burden (e.g., thinking, deciding) did you experience while using each type of AI?*


<img src="charts/mental_none.png" alt="Mental Burden - No Time Limit" width="50%"><img src="charts/mental_60.png" alt="Mental Burden - 60 Seconds" width="50%">


#### Helpfulness


*Question text: How helpful did you find each type of AI in assisting the Spanish translation quality assessment?*


<img src="charts/help_none.png" alt="Helpfulness - No Time Limit" width="50%"><img src="charts/help_60.png" alt="Helpfulness - 60 Seconds" width="50%">


#### Future Use


*Question text: Would you use each type of AI again in the future?*


<img src="charts/future_none.png" alt="Future Use - No Time Limit" width="50%"><img src="charts/future_60.png" alt="Future Use - 60 Seconds" width="50%">


### AI Participants


To check how closely an LLM simulating a participant matches human behavior, we also had three AI participants complete the same survey. Each was instructed to answer from a given language profile, and each disclosed in its free-text response that it was an AI simulation. Their raw responses are in `AI-participant-results.csv`; they are not included in any of the human results above.


We compared each AI participant with the human participants who reported exactly the same English and Spanish proficiency, using the same decision accuracy and confidence weighted accuracy (CWA) measures as above:


| AI participant | English | Spanish | Time limit | Matched humans (same time limit) |
|---|---|---|---|---|
| AI-1 | Long, difficult texts | Some words and very simple sentences | None | 8 (7) |
| AI-2 | Long, difficult texts | Some words and very simple sentences | 60 seconds | 8 (1) |
| AI-3 | Everyday texts | Some words and very simple sentences | 60 seconds | 4 (3) |


Human values are the matched group's mean, with the lowest and highest individual participant in parentheses:


| | Independent Accuracy | Assisted Accuracy | Independent CWA | Assisted CWA |
|---|---|---|---|---|
| **AI-1** | 0.75 | **1.00** | 0.40 | **0.90** |
| Matched humans | 0.63 (0.38–0.88) | 0.75 (0.50–1.00) | 0.18 (−0.05–0.53) | 0.42 (0.00–0.73) |
| **AI-2** | **1.00** | **1.00** | **0.63** | **0.88** |
| Matched humans | 0.63 (0.38–0.88) | 0.75 (0.50–1.00) | 0.18 (−0.05–0.53) | 0.42 (0.00–0.73) |
| **AI-3** | 0.88 | **1.00** | 0.45 | **0.85** |
| Matched humans | 0.63 (0.38–0.88) | 0.77 (0.63–0.88) | 0.21 (−0.13–0.53) | 0.41 (0.31–0.53) |
| **All AI (3)** | 0.88 | **1.00** | 0.49 | **0.88** |
| All matched humans (12) | 0.63 | 0.76 | 0.19 | 0.42 |


We note four key takeaways from these results:
1. The AI participants were not representative of humans with the same language profile. After AI assistance, all three answered every sentence correctly, and their assisted CWA (0.85 to 0.90) was higher than that of any matched human participant (at most 0.73).
2. The gap is larger for CWA than for decision accuracy, meaning the AI participants were not only correct more often but also reported higher confidence when they were correct.
3. The AI participants' individual decisions agreed with those of matched humans only 56% to 69% of the time before assistance and 75% to 77% after. Humans were split on many sentences, while the AI participants almost always chose the gold label.
4. By feedback mechanism, the AI participants' only independent errors were on sentences paired with LLM Explanations (0.50 accuracy, from two sentences answered by AI-1), the mechanism on which matched humans scored highest independently (0.75). With only two sentences per mechanism per participant, this should not be read as a real difference.


These comparisons involve only three AI participants, so we do not run significance tests on them. The time limit is also unlikely to affect an AI participant the way it affects a human, and AI-2 has only one matched human in the same time-limit condition.


## Conclusions & Limitations


We could not directly confirm the results of the original paper, as LLM Explanations, an explicit feedback mechanism, did perform better than Backtranslation, an implicit feedback mechanism. Further, we observed that setting a time limit of 60 seconds yielded less accurate decision making only with Error Highlighting, and no other feedback mechanism. At the same time, we did not observe that setting a time limit of 60 seconds yielded higher reliance on AI feedback, and we in fact found the opposite. Lastly, we found that despite lower performance, participants still preferred Backtranslation over the other feedback mechanisms.


There are two limitations of this work we wish to address. First is a lack of sufficient participants. We acknowledge that the statistical power of our results is quite limited due to our small sample and treatment group sizes. Only a handful of the paired comparisons reached significance, and none survived correction for multiple comparisons. Second, we did not account for any prior biases that participants may have had towards generative AI, which may have skewed perception of the AI feedback mechanisms nonuniformly.


## References


[1] Ki et al. Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation. EMNLP 2025. https://aclanthology.org/2025.emnlp-main.606/


[2] Lopez Vera A. Ethical Risks and Structural Implications of AI-Mediated Medical Interpreting. JMIR AI. 2026 Feb 5;5:e88651. doi: 10.2196/88651. PMID: 41643212; PMCID: PMC12875660.


[3] Bernard et al. Impact of language barrier on acute care medical professionals is dependent upon role. Journal of Professional Nursing 22, 6 (2006), 355–358.


[4] Almazrouei et al. A method to induce stress in human subjects in online research environments. Behav Res Methods. 2023 Aug;55(5):2575-2582. doi: 10.3758/s13428-022-01915-3. Epub 2022 Jul 25. PMID: 35879504; PMCID: PMC9311341.

