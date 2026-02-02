🧠 DecideSafe AI
Fatigue-Resilient Decision Support System

Explainable • Causal • Risk-Aware Artificial Intelligence

📌 Overview

Human decision-making deteriorates under cognitive fatigue, leading to costly and sometimes catastrophic errors in high-stakes environments such as healthcare, aviation, and industrial operations.

DecideSafe AI is an advanced decision intelligence system designed to detect, explain, and mitigate human decision fatigue using a combination of machine learning, explainable AI (XAI), causal inference, and risk analytics.

This project moves beyond conventional AI by explicitly modeling human cognitive state as a first-class input to decision safety.

🎯 Key Objectives

Detect human decision fatigue in real time

Explain why fatigue is predicted (model transparency)

Quantify operational risk arising from fatigue

Provide actionable, human-centric safety recommendations

🚀 Core Features

Fatigue Classification Engine
Multiclass fatigue prediction: Low | Moderate | High

Explainable AI (SHAP)
Transparent feature-level explanations for every prediction

Risk Scoring & Safety Engine
Converts fatigue probabilities into actionable safety states:

SAFE

SLOW DOWN

TAKE A BREAK

Causal Analysis (DoWhy)
Identifies true cause-effect relationships (e.g., sleep → fatigue)

Human-in-the-Loop Design
AI assists decisions, humans retain final control

Interactive Gradio Interface
Real-time fatigue insights and safety alerts

🧠 Input Features

The system models both physiological and cognitive factors:

Feature	Description
Hours Awake	Continuous wakefulness duration
Decisions Made	Cognitive workload indicator
Sleep Duration	Recovery & biological rhythm
Stress Level	Psychological load
Cognitive Load	Task complexity & mental effort
🎯 Output

Fatigue Level: Low / Moderate / High

Risk Score: Continuous risk quantification

Safety Recommendation: Context-aware intervention guidance

🏗️ System Architecture
Human Factors Data
        ↓
Preprocessing & Feature Engineering
        ↓
XGBoost Multiclass Model
        ↓
Explainability Layer (SHAP)
        ↓
Risk & Safety Engine
        ↓
Gradio Decision Support Interface

📊 Model Performance

Model: XGBoost (Multiclass Classification)

Accuracy: ~98%

Balanced Precision, Recall & F1-Score

Strong generalization on unseen data

Why XGBoost?

Excellent performance on tabular data

Built-in regularization

Robust multiclass handling

Industry-proven reliability

🔍 Explainable AI with SHAP

Transparency is critical in safety-oriented AI systems.

SHAP provides:

Global feature importance

Instance-level explanations

Clear identification of fatigue drivers such as:

Hours Awake

Sleep Quality

Decision Load

This transforms the model from a black box into a trustworthy decision partner.

🔗 Causal Intelligence (DoWhy)

Unlike correlation-based ML, DecideSafe AI incorporates causal inference to answer:

What actually causes fatigue?

Using DoWhy, the system:

Builds causal graphs

Controls for confounders

Estimates true causal effects

This enables evidence-based interventions, not just predictions.

🛠️ Technology Stack

Python

XGBoost

SHAP

DoWhy

Scikit-learn

Pandas / NumPy

Gradio

📂 Repository Structure
DecideSafe-AI/
│
├── DecideSafe_AI_Fatigue_Resilient_Decision_System.ipynb
├── DecideSafe-AI-Fatigue-Resilient-Decision-Support-System.pptx
├── README.md
└── LICENSE

🎓 Academic & Research Relevance

Suitable for IIT-level capstone / final-year projects

Demonstrates:

ML engineering

Explainable AI

Causal reasoning

Human-centric AI design

Aligns with modern AI safety & decision intelligence research

🔮 Future Scope

Wearable sensor integration (heart rate, EEG, sleep trackers)

Adaptive personalized risk thresholds

Team-level fatigue modeling

Real-time deployment in safety-critical domains

🏁 Conclusion

DecideSafe AI represents a next-generation approach to decision support—where human cognition, transparency, causality, and safety are central to AI system design.

Smarter AI doesn’t replace humans — it protects them.
