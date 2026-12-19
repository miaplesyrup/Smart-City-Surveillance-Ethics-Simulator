
# Matanglaya City AI Surveillance Ethics Simulator

An interactive ethics simulator exploring the trade-offs involved in deploying an AI-powered CCTV surveillance system in a fictional Philippine city.

**Course:** IS 201: Computer Ethics  
**Team:** JustIEEECS League  
**Semester & Academic Year:** First Semester A.Y. 2026-2027

## Live Demo

[Launch the Matanglaya City AI Surveillance Ethics Simulator](https://miaplesyrup.github.io/Smart-City-Surveillance-Ethics-Simulator/)

## Project Overview

Matanglaya City is a fictional Philippine city considering the deployment of an AI-powered CCTV network across its streets, neighborhoods, and transport hubs.

The simulator allows users to explore how different surveillance policies and technical configurations can affect public safety, individual rights, institutional accountability, and environmental sustainability.

By changing six system decisions, users can observe how the model calculates corresponding changes across six consequence indicators. The project aims to make ethical trade-offs visible and encourage critical thinking about responsible technology governance.

## Features

### 1. Interactive Policy Simulator

Users can configure six decision variables:

- **Camera Placement** – Distribution of cameras across the city, high-crime areas, or transport hubs.
- **Recognition Capability** – Object and incident detection, facial recognition against a watchlist, or identification of everyone in view.
- **Retention Period** – Live-only processing, one-month retention, or one-year retention.
- **System Operator and Data Control** – Government operation and control, shared arrangements, or vendor operation and control.
- **Human Review of Alerts** – Automatic action, human verification, or human verification with resident appeal.
- **Access Controls** – Open access, role-based access, or strict role-based access with additional safeguards.

### 2. Six Consequence Indicators

The simulator evaluates each configuration across six independent indicators:

1. Equity of Impact
2. Data Security
3. Privacy
4. Accountability
5. Public Safety Effectivity
6. Environmental Sustainability

Each indicator starts at a baseline score of 50 on a scale of 0–100. Higher scores represent better modeled outcomes.

### 3. Rule-Based Scoring System

The simulator uses a deterministic scoring model. Each selected decision option contributes predefined numerical adjustments to the relevant indicators.

The model also includes five conditional interactions that apply additional adjustments when specified combinations of decisions occur.

Final scores are restricted to the 0–100 range.

The assigned weights are evidence-informed modeling judgments. They are illustrative values, not empirical measurements or predictions of actual city outcomes.

### 4. Interactive Analysis

The simulator provides additional feedback to help users interpret their selected configuration:

- **Active Ethical Trade-Off** – Summarizes the competing considerations associated with the selected decisions.
- **Triggered Cross-Variable Interactions** – Identifies conditional rules activated by the current configuration.
- **Rule Trace** – Explains why particular scores changed.
- **Who Gains, Who Loses** – Highlights stakeholder groups affected by the selected configuration.

Users can also explore the **Rights-Balanced** and **Maximum Dragnet** presets or reset the simulator to its default state.

### 5. Model Documentation

The **How the Model Works** page presents the scoring methodology, decision-to-indicator weight matrix, five conditional interactions, and IF–THEN–BECAUSE rule justifications.

The **References & Team** page provides supporting references, model-wide assumptions and limitations, project contributions, and the declaration of generative AI use.

## How to Use

1. Open the [live simulator](https://miaplesyrup.github.io/Smart-City-Surveillance-Ethics-Simulator/).
2. Review the scenario and the six policy decisions on the Home page.
3. Navigate to **Simulator**.
4. Select an option for each of the six decision variables.
5. Observe how the consequence indicator scores update.
6. Review the active ethical trade-offs, triggered interactions, rule trace, and stakeholder impacts.
7. Try the available presets to compare different policy configurations.
8. Visit **How the Model Works** to examine the scoring rules and their justifications.
9. Visit **References & Team** for supporting sources and project documentation.

## Technology Stack

- **HTML5** – Structure and content.
- **Tailwind CSS** – Responsive interface styling, loaded through the Tailwind CDN.
- **JavaScript** – Decision logic, rule-based calculations, conditional interactions, and dynamic interface updates.
- **GitHub Pages** – Website hosting and deployment.

## Model Scope and Limitations

The simulator is an educational model designed to illustrate potential ethical trade-offs in AI-powered urban surveillance.

Its scores are based on predefined rules and hypothetical weights. They do not represent actual measurements of Matanglaya City or predict the real-world effects of surveillance deployment.

The model simplifies complex social, legal, technical, and institutional conditions. Its outputs should therefore be interpreted as structured illustrations for ethical analysis rather than definitive policy recommendations.

## References and Legal Context

The project draws on Philippine data privacy law, relevant academic research, international ethical guidance, and materials concerning facial recognition, algorithmic bias, human oversight, and responsible technology governance.

Supporting references and citations are provided in the **References & Team** section of the simulator.

## Academic Integrity and Generative AI Disclosure

Generative AI was used to assist with aspects of the website's development, including the HTML/Tailwind CSS layout, JavaScript rule-calculation structure, and interactive interface components.

Project members independently reviewed the policy variables, stakeholder definitions, rule justifications, legal and academic references, and scoring calculations. The simulator executes predefined JavaScript rules; it does not generate AI-based decisions or judgments at runtime.
