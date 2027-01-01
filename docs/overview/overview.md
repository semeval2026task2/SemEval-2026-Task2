# Overview

<!-- Tighten the rule and badge spacing -->
<style>
  /* shrink the hr spacing under the H1 */
  /* badge row */
  .badges { display:flex; gap:10px; align-items:center; flex-wrap:wrap; margin: 0; }

  /* kill the theme's top/bottom image margins just for these badges */
  .badges img {
    display:inline-block !important;
    margin: 0 !important;
    vertical-align: middle;
    height: 28px;            /* tweak size here (e.g., 24–36px) */
  }
</style>




<!-- Use an explicit <hr> with small margin (instead of markdown ---) -->
<hr style="margin:10px 0 14px">

<div class="badges">
  <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/citation">
    <img src="https://img.shields.io/badge/Citation-green?style=for-the-badge&logo=google-scholar&logoColor=white" alt="Citation">
  </a>
  <!-- <a href="https://aclanthology.org/2026.semeval-1.451/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Task%20Paper-ACL%20Anthology-ed1c24?style=for-the-badge" alt="Task Paper on ACL Anthology">
  </a> -->
  <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/">
    <img src="https://img.shields.io/badge/SemEval2026%20Task%202%20Website-blue?style=for-the-badge" alt="SemEval2026 Task 2 Website">
  </a>
  <a href="https://www.codabench.org/competitions/9963/">
    <img src="https://img.shields.io/badge/Codabench%20Competition%20Page-purple?style=for-the-badge" alt="Codabench Competition Page">
  </a>
  <a href="https://github.com/semeval2026task2/EmotionValArouTimeVariation2026">
    <img src="https://img.shields.io/badge/GitHub%20Repository-yellow?style=for-the-badge&logo=github" alt="GitHub Repository">
  </a>
  <!-- <a href="https://download-directory.github.io/?url=https://github.com/semeval2026task2/EmotionValArouTimeVariation2026/tree/main/datasets" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/⬇ Download Dataset (ZIP)-2ea44f?style=for-the-badge" alt="Download Dataset">
  </a> -->
  <a href="https://download-directory.github.io/?url=https://github.com/semeval2026task2/EmotionValArouTimeVariation2026/tree/main/semeval2026-task2-eval" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/⬇ Download Evaluation Script (ZIP)-2ea44f?style=for-the-badge" alt="Download Evaluation Script">
  </a>
</div>



<hr style="margin:10px 0 14px">

<style>
  .announcement {
    background: #eef7fb;         
    border: 1px solid #d9ecf7;
    padding: 18px 22px;
    border-radius: 12px;
    font-size: 1.15rem;
    line-height: 1.5;
    margin-bottom: 16px; 
    box-shadow: inset 0 1px 0 rgba(0,0,0,0.03);
  }
  .announcement a { font-weight: 600; text-decoration: none; }
  .announcement a:hover { text-decoration: underline; }

  details {
    margin-bottom: 20px;
  }
  
  summary {
    text-align: right;  /* <--- This moves the text to the right */
    cursor: pointer;
    color: #777;        /* Made slightly lighter to be subtle */
    font-size: 0.9rem;
    font-weight: 600;
    padding: 4px 0;
    user-select: none;
    outline: none;
    list-style: none; 
  }

  summary::-webkit-details-marker { display: none; }

  summary::before {
    content: '+ ';
    display: inline-block;
    width: 15px;
    font-weight: bold;
  }
  
  details[open] summary::before { content: '− '; }
  
  details[open] summary { margin-bottom: 10px; }
</style>
<div class="announcement" role="status" aria-live="polite">
  🏆 <strong>We are happy to announce that we have won the Best Task Description Paper Award at SemEval 2026!</strong> Thank you to all participants, organizers, and the SemEval committee for making this happen. <a href="https://aclanthology.org/2026.semeval-1.451/" target="_blank" rel="noopener noreferrer">Read the paper</a>
</div>









<!-- <details>
  <summary>View older announcements</summary>
  <div class="announcement" role="status" aria-live="polite">
    The datasets are publicly released on our <a href="https://github.com/semeval2026task2/EmotionValArouTimeVariation2026/tree/main/datasets" target="_blank" rel="noopener noreferrer">GitHub</a>.
</div>
  <div class="announcement" role="status" aria-live="polite">
   <strong>[IMPORTANT]</strong> Please find ACL 2026 Workshop Presenter Guide <a href="https://docs.google.com/presentation/d/1XTMSJ3Ot5uoKZNSVFRw1i0wSljYiXw0Spqy-Iv-UDzA/edit?usp=drive_link" target="_blank" rel="noopener noreferrer">HERE</a>.
</div>
  <div class="announcement" role="status" aria-live="polite">
    <strong>[April 11]</strong> Paper decisions and reviews are available. Please reach out if you haven't received them yet or have any questions.
</div>
  <div class="announcement" role="status" aria-live="polite">
    <strong>[March 2]</strong> Reviewing Assignments Sent Out. Please check the softconf/START portal. Due: March 18, 2026.
</div>
<div class="announcement" role="status" aria-live="polite">
    <strong>[Feb 26]</strong> Paper Submissions Checklist released to help you finalize your paper submissions. Please check the <strong>Paper Submission Instructions Tab</strong>.
</div>
<div class="announcement" role="status" aria-live="polite">
    <strong>[Feb 23]</strong> Gold Labels Released; <strong>Paper Submission Instructions tab</strong> released and deadline extended by 2 days upon request (please see forum post).
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Feb 20]</strong> Leaderboard Ranking Released; Post-Deadline-Submissions Scores Released! Please view Leaderboard tab for more details
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Feb 14]</strong> Leaderboard Released! Please view Leaderboard tab for more details
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Feb 9]</strong> Additional baseline metrics for Subtask 1 have been released. These updates are available in the <strong>Baselines</strong> tab; please note that these metrics are derived from the Linear(BERT) baseline.
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Feb 7]</strong> Your scores are released individually to your team member's email who filled out the mandatory form. The leaderboard will be finalized and released later (tentatively Feb 13)
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Feb 6]</strong> Due to technical issues, <strong> the scores leaderboard is delayed</strong>. We are working to release it by tomorrow <strong>(Feb 7)</strong>. Stay tuned!
</div>

  <div class="announcement" role="status" aria-live="polite">
  <strong>[Jan 27]</strong> System submission deadline extended to accommodate Sunday and Codabench downtime. <strong>New deadline: January 28</strong>
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Jan 8]</strong> Evaluation Data Updated in the <strong>Files</strong> section on Codabench named <code>TEST_RELEASE_5JAN2026</code>. </br> <strong>Note:</strong> Scores will be released along with the leaderboard.
</div>

<div class="announcement" role="status" aria-live="polite">
  <strong>[Jan 5, 2026] Evaluation Data & Baselines Released! and Evaluation Phase has Started!</strong> 
  Test data is stored in the <strong>Files</strong> section on CodaBench named <code>TEST_RELEASE_5JAN2026</code>. 
  For details, please check the <strong>Baselines</strong> and <strong>Test Data</strong> tabs.
</div>

  <div class="announcement" role="status" aria-live="polite">
  <strong>[Dec 17, 2025] Format Checker released!</strong> Please try submitting your predictions.zip with prediction CSV (check Submission Instruction for details). Evaluation phase will begin January 10, 2026. Keep an eye out for the evaluation data release shortly before that.
</div>
  <div class="announcement" role="status" aria-live="polite">
  <strong>[Dec 6, 2025] Evaluation Details released!</strong> Check it out at <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/evaluation">Evaluation</a>. Evaluation phase will begin January 10, 2026. Keep an eye out for the evaluation data release shortly before that.
</div>
  <div class="announcement" role="status" aria-live="polite">
    <strong>[Sep 3, 2025] Training data released!!!</strong> Have fun participating in the shared task competition!!
  </div>

  <div class="announcement" role="status" aria-live="polite">
    <strong>[Aug 8, 2025] The competition is now open</strong> and participation sign-up ends
    <strong>January 9, 2026</strong>. Please see the
    <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/important-dates">
      Important Dates
    </a>
    for the estimated timeline and 
    <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/getting-started">
      Getting Started
    </a> 
   for instructions.
  </div>
</details> -->




<div style="padding: 2.5em 0 2em;">
<p style="font-size: 1.9em; line-height: 1.25; margin: 0 0 1.6em; color: #000;">
<strong>SemEval-2026 Task 2:</strong> Predicting Variation in Emotional Valence and Arousal over Time from Ecological Essays
</p>

<img src="images/SemEval-2026_Task_2_v2.png" alt="Traditional emotion assessment compared with psychologically and longitudinally grounded emotion assessment" style="width: 100%; height: auto; margin: 0;">
</div>

<p style="font-size: 0.9em; color: #555; margin-top: 0.2em;">
Figure 1: Moving from traditional emotion assessments to psychologically and longitudinally grounded emotion assessments.
</p>

Emotions are a fundamental aspect of human expression. The widely used *affective circumplex model* proposes that all emotions can be described as points in a two‑dimensional space defined by **valence** (pleasantness) and **arousal** (activation) (Figure 2). Affect assessment benefits many applications, such as assessing customer satisfaction, well‑being, and mental health. Most prior NLP work on affect has focused on social‑media datasets whose momentary affect is judged by annotators. However, by their very nature, emotions are subjective and change over time; they are best described by the person experiencing them in their natural environment, not by annotators perceiving affect from social‑media posts. To the best of our knowledge, no publicly available datasets account for these characteristics.

This shared task aims to reduce this gap by introducing a **longitudinal** dataset (Figure 1) (“ecological essays and feeling words”) collected over multiple years (2021 – 2024) consisting of real‑time essays and feeling words ((e.g., happy, calm, sad, etc.) written by U.S. service‑industry workers about “how they are feeling.” More statistics on the data can be found in the <a href="https://semeval2026task2.github.io/SemEval-2026-Task2/data-statistics">
    Data Statistics
  </a> tab. The essays and feeling words represent *ecologically embedded affect*—allowing the study of emotions in their natural environment—and are associated with self‑reported affect over the circumplex (Figure 2). This enables us to analyze changes in affect over shorter timespans and situations (e.g., different days and different times of the day) as well as over longer periods (e.g., across years). 



The data in this task consist of chronological texts (essays and feeling words) written by various people. Each text is associated with self‑reported **valence** (V) (0 – 4, highly negative to highly positive affect) and **arousal** (A) (0 – 2, low to high energy) scores.

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; align-items: center; margin: 1em 0;">
  <img src="https://i.imgur.com/L1hODvI.png" alt="Russell's affective circumplex model" style="width: 100%; height: auto; margin: 0;">
  <img src="https://i.imgur.com/8cb5KOI.png" alt="Affective circumplex grid used for self-reporting affect" style="width: 100%; height: auto; margin: 0;">
</div>

<p style="font-size: 0.9em; color: #555; margin-top: 0.2em;">
  Figure 2: Left: Affective circumplex model reflecting the two-dimensional space of valence (pleasantness) and arousal (activation) used to describe emotions. Right: The affective circumplex grid used to self-report affect
during the collection of ‘ecological essays and feeling words’ dataset.
</p>

## Importance and Impact

This task represents a shift toward modeling emotion as a lived, dynamic experience rather than an annotated perception of expressed emotion or a single static snapshot. Unlike social media datasets, which often must rely on performative or the "perceived" affect as annotated by third parties, the longitudinal ecological essays and feeling words offer introspective, self-reported data grounded in natural, real-world settings. This allows for the development of models that not only generalize across individuals but also adapt to the emotional rhythms of a single person over time, crucial for building tools that are emotionally intelligent and personalized. The data's temporal depth and free-text format provide a rare opportunity to uncover how subtle verbal behavioral cues track with self-identified internal affective states, enabling research into affective trajectories, tipping points, and resilience. By modeling how emotions unfold and are conveyed in self-described experience — rather than merely how they are perceived by outside parties, we open the door to next-generation affective systems that can proactively support mental health, augment therapeutic processes and interventions, and bridge into smarter, ambient, emotion-aware technologies.

The NLP community has huge collections of datasets labeled with "sentiment" (e.g., how people like a given movie or product, based on the number of stars they give it), but a dearth of datasets that are labeled with actual first-person affective experience. Studying such data will allow the community to understand the similarity and difference between first-party experiences and third-party annotations. Being able to assess affect, longitudinally, can also offer a step towards assessment tools for personalized mental health care, and will eventually allow better connection to objective behaviors.

## Ethical Considerations

This work was produced as part of the "Data Science and Alcohol Consumption Study" which collected ecological essays and words dataset as well as self-report affective circumplex. The entire study underwent ethical review by an academic IRB, and the further substudy to consent and release the ecological essays, basic demographics, and emotions scores underwent additional review and approval the IRB. All participants consented to have this anonymized data shared publicly for research purposes. Participants were not asked to enter any identifiable information in this data and we took additional steps to remove named entities (named persons, places, organizations, or things) or contact information (phone numbers, addresses, URLs) from the written responses via an automated named entity and contact recognizer. We then manually reviewed the data to verify anonymization before release.

While our shared task predicts emotions from ecological essays and feeling words, such automated systems should not be mistaken for objective measures of emotional state. Language is inherently subjective and shaped by personal, social, and cultural contexts, meaning that similar emotions may be expressed differently across individuals. Ignoring this variability risks oversimplifying or misrepresenting emotions, making it essential to interpret predictions with caution and a clear awareness of these limitations. More on ethics for AI tasks can be found at https://aclanthology.org/2022.acl-long.573/.

