# AI-Assisted Cybersecurity Investigations

# About This Repository

This repository documents practical cybersecurity investigations using Generative AI as an investigation assistant. The main objective is to understand how AI can support security analysts, where its limitations exist, and why complete information and investigation context are essential for accurate security assessments.

Investigation Objective

This project explores how missing context can lead AI to produce incorrect security conclusions and false positives.

In one practical investigation, network log entries were initially provided to AI without explaining the purpose of the destination server. Based on the available information, AI classified the activity as a potential DDoS attack.

Additional context was then provided, explaining that the destination IP hosted an online examination system and that multiple students were legitimately accessing it simultaneously.

After reassessing the same logs with this context, AI corrected its initial assessment. It found no sufficient evidence to confirm a volumetric DDoS attack, while identifying unusual port activity that still required verification.

# Key Learning

This investigation demonstrated that:

- AI can misinterpret legitimate activity when important context is missing.
- Incomplete information can lead to false-positive security alerts.
- Providing relevant environmental and business context can improve AI-generated assessments.
- AI findings must be verified against actual evidence.
- AI should support security analysts, not replace their investigation and judgment.

# Investigation Approach

1. Provide security logs to AI without additional context.
2. Examine its initial threat assessment.
3. Provide relevant environmental and operational context.
4. Ask AI to reassess the same evidence.
5. Compare both assessments and identify changes.
6. Evaluate the final findings and remaining uncertainties.

# Important Note

AI-generated conclusions are not automatically treated as confirmed incidents. All findings require evidence-based validation and human judgment.

All investigations are conducted for educational and cybersecurity learning purposes.
