# CMSC 848A Final Project 

**Authors:** Samuel Miller, Alexei Chen, Yi Wen

**Paper reproduced and tested:** [Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation](https://aclanthology.org/2025.emnlp-main.606/) (Ki et al., EMNLP 2025)

## Intstructions

Deliverables — graded separately. The repository, with a two-page README, carries the substance (25%) and is graded on five lines: the claim you tested, what you did, what happened, what you conclude, and honesty about what didn't work. The 12-minute team talk on December 1 and December 8 (slides allowed — the one presentation where they are) is graded as a presentation (15%): a clear claim, a clean story, evidence shown honestly, and landing on time. Negative results are explicitly welcome — "the result does not replicate under X" is a finding.

## Background & Motivation

### Prior Work

The paper we are reproducing in the project is *Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation* [1]. This paper aims to evaluate how different types of AI-powered feedback mechnaisms help humans assess machine translation quality. The authors use four different AI-powered feedback mechanisms:

1. Error Highlighting
2. LLM Explanation
3. Backtranslation
4. Q&A Tables

Each of these mechanisms are situated within a realistic Machine Translation (MT) scenario, where monolingual English speakers decide whether is is safe to share a machine translated sentence containing potentialy important/sensitive information. 

In the study, participants are asked to independently judge if a machine translated sentence is shareable, then are provided AI feedback, and asked if they still wish to keep their answer the same. The data is collected, and the authors run three main comparisons among the feedback mechansims to discern how participants fared:

1. The first comaprison the authors present is using Decision Accuracy, essentially checking how often participants made the correct decision in each treatment condition, yielding eight measures to compare: independent and AI-assisted assessment accruacy per feedback mechanism. 
2. The second comparison the authors present uses what they call Confidence Weighted Accuracy. Alongside each judgement, participants were asked to rate how confident they felt. Essentially, the same comparison is run again, except instead of a simple accuracy measure, scores are weighted against confidence.
3. The third main comparison the authors present measures appropriate reliance on the AI feedback mechanism. For each feedback mechanism, the switch percentage is calculated (i.e. how often trusting/disbelieving the feedback led to (in)appropriate reliance by choosing to either switch the shareability judgemnt or keep it as is).

The authors genrally found that the implicit feedback mechanisms (Backtranslation and Q&A Tables) yielded higher accuracies and were perceived as more helpful than the explicit mechanisms (Error Highlighting and LLM Explanation). 

### Our Contributions

We seek to first replicate the previous findings, and then test if they still hold under simulated stress. In a real-world scenario, there is likely to be more factors that can influence human deciion making than there are in a controlled experiment. AI-mediated interpretation in the medical field, for example, is rife with opportunities for misunderstandings [2]. We also know that language barriers can be a significant source of stress for both medical practitioners and patients [3]. It stands to reason that the effects of this stress should be taken into account when evaluating human behavioral patterns when using AI feedback to help assess shareability in the experiment run by Ki et al. 

To that end, we aim to test this by rerunning the original experiment run by the authors, adding in a time limit treatment condition to simulate stress among participants. It has been shown by Almazrouei et al. that for general reasoning and mathematical questions, introducing a time limit increases participants reported anxiety and stress, and is a reasonable way to simulate stress in an online study [4]. 


## Experimental Design & Methodology

Our experimental design is almost exactly the same as the original paper, with four key modifications:
1. We split the participants into two groups, those who have a time limit, and those who do not. Participants assigned to the time limit group recieve a modified experiemtnal scenario, where they are instructed that they are on a time crunch and that it is vital that they provide responses quickly.
2. Due to our initial expectations to have a lower number of participants, we modify the original betwen-subjects design to be within-subjects. Rather than have each participant be assigned one feedback mechanism, we use a balanced latin square so that each participant sees each treatment the same amount of times, and each question is paired with each AI feedback mechanism equally across participants. 
3. Due to participant-related constraints, we pick eight sentence pairs from the dataset used in the orignal paper to keep our study short.
4. Instead of their self-hosted platform, we run our study on the UMD Qualtrics system to allow for ease of collecting data.

A copy of our survey can be found in `survey.qsf`. A word document containing all the questions we asked participants can be found in `survey.docx`, and a visual representation of our survey flow and randomization scheme can found in `survey_flow.pdf`. 

### Hypotheses

1. The results of the original study will be upheld
2. The addition of stress will cause participants to make more errors.
3. The addition of stress will cause participants to have more reliance on feedback mechanisms that have lower mental burden to use.

### Data

The eight sentences and translations we used were sampled from the data used in the original study. We generated our own Error Highlighting and LLM explanations by prompting Sonnet 5. We used Google Translate to generate the backtranslations. Lastly, we somewhat crudely recreated the AskQE framework to generate Q&A Tables using separate instances of prompting Sonnet 5. The full dataset we used in the survey is collected into `curated_translations_and_feedback.csv`.

## Results

We elicited responses from 22 participants. The raw results from the survey can be found in `full_survey_results.csv`. The code used to calculate and generate the results can be found in `stats.ipynb`.

### Decision Accuracy

The results for decision accuracy are shown below. We note four key takeaways from these results:
1. Unlike in the original paper, we do not observe that the independent assesments across treatments are contained within a reasonable margin. Our best explanation for this is that we simply did not elicit enoiugh responses to have robust results.
2. With the exception of Error Highlighting in the time-limited condition, AI assistance generally resulted in improved decision accuracy. 
3. Unlike the original paper, we note that LLM Explanations generally yielded greater accuracy gains than Backtranslations.
4. There does not seem to be much difference between the time-unlimitied and time-limited results.

<!-- ![Decision Accuracy - No Time Limit](charts/dec_acc_none.png){width=50%}
![Decision Accuracy - 60 Seconds](charts/dec_acc_60.png){width=50%} -->

<img src="charts/dec_acc_none.png" alt="Decision Accuracy - No Time Limit" width="50%"><img src="charts/dec_acc_60.png" alt="Decision Accuracy - 60 Seconds" width="50%">

### Confidence Weighted Accuracy

The results for confidence weighted accuracy are shown below. We note four key takeaways from these results:
1. As with decision weighted accuracy, we do not observe that the independent assesments across treatments are contained within a reasonable margin. 
2. When accounting for confidence, we find that accross the board, AI assistance generally resulted in improved accuracy, with the notable exception of Backtranslation under a time limit. 
3. Once again, we note that LLM Explanations generally yielded greater accuracy gains than Backtranslations.
4. There does not seem to be a significant pattern in the difference between time-unlimitied and time-limited results. This may very well be from a number of responses that is less than sufficient for this analysis.

<img src="charts/cwa_none.png" alt="Confidence Weighted Accuracy - No Time Limit" width="50%"><img src="charts/cwa_60.png" alt="Confidence Weighted Accuracy - 60 Seconds" width="50%">

*Note that when bars appear missing, it just means that the score for that bar is 0*

### Switch Percentage

The results for switch percentage are shown below. We note three key takeaways from these results:
1. LLM Explanations generally yielded better reliance patterns
2. Participants showed poorer reliance patterns in the time-limited conditions, possibly indicating that the simulated stress did impact their decision making negatively.
3. Underreliance on the AI feedback was larger in the time-limited condition, indicating that the simulated stress caused participants to be less likely to accept AI recommendations.

<img src="charts/switch_none.png" alt="Switch Percentage Breakdown - No Time Limit" width="50%"><img src="charts/switch_60.png" alt="Switch Percentage Breakdown - 60 Seconds" width="50%">

### Post Survey

As in the original work, we ran a brief post-survey to gather participant feedback. The results are shown below. We note two key takeaways from these results:
1. Participants by and large found backtranslation to be the most helpful, have the least mental burden, and are most likely to choose to use that method in the future. This is despite the fact that the actual benefits of doing so don't seem to bear out in our findings.
2. We found very little difference between the time-unlimited and time-limited treatment groups, indicating that our method of stress simulation did not much impact their percieved use of these tools.

Four participants elected to provide a brief qualitative response to further explain their decisions for the helpfulness rating. Ultimately, these participants complained that the mechanisms other than Backtranslation, especially Error Highlighting, felt nearly useless to them, as they felt it did not give them much additional information that was useful in decision making.

#### Mental Burden

*Question text: How much mental burden (e.g., thinking, deciding) did you experience while using each type of AI?*

<img src="charts/mental_none.png" alt="Mental Burden - No Time Limit" width="50%"><img src="charts/mental_60.png" alt="Mental Burden - 60 Seconds" width="50%">

#### Helpfulness

*Question text: How helpful did you find each type of AI in assisting the Spanish translation quality assessment?*

<img src="charts/help_none.png" alt="Helpfulness - No Time Limit" width="50%"><img src="charts/help_60.png" alt="Helpfulness - 60 Seconds" width="50%">

#### Future Use

*Question text: Would you use each type of AI again in the future?*

<img src="charts/future_none.png" alt="Future Use - No Time Limit" width="50%"><img src="charts/future_60.png" alt="Future Use - 60 Seconds" width="50%">

## Conclusions & Limitations

We could not directly confirm the results of the original paper, as LLM Explanations, an explicit feedback mechanism, did perform better than Backtranslation, an implicit feedback mechanism. Further, we observed that setting a time limit of 60 seconds yielded less accurate desicion making only with Error Highlighting, and no other feedback mechanism. At the same time, we did not observe that setting a time limit of 60 seconds yielded higher reliance on AI feedback, and we in fact found the opposite. Lastly, we found that despite lower performance, participants still preferred Backtranslation over the other feedback mechanisms.

There are two limitations of this work we wish to address. First is a lack of sufficient participants. We acknowledge that the statistical power of our results is quite limited due to our small sample and treatment group sizes. Second, we did not account for any prior biases that participants may have had towards generative AI, which may have skewed perception of the AI feedback mechanisms nonuniformly.

## References

[1] Ki et al. Should I Share this Translation? Evaluating Quality Feedback for User Reliance on Machine Translation. EMNLP 2025. https://aclanthology.org/2025.emnlp-main.606/

[2] Lopez Vera A. Ethical Risks and Structural Implications of AI-Mediated Medical Interpreting. JMIR AI. 2026 Feb 5;5:e88651. doi: 10.2196/88651. PMID: 41643212; PMCID: PMC12875660.

[3] Bernard et al. Impact of language barrier on acute care medical professionals is dependent upon role. Journal of Professional Nursing 22, 6 (2006), 355–358.

[4] Almazrouei et al. A method to induce stress in human subjects in online research environments. Behav Res Methods. 2023 Aug;55(5):2575-2582. doi: 10.3758/s13428-022-01915-3. Epub 2022 Jul 25. PMID: 35879504; PMCID: PMC9311341.