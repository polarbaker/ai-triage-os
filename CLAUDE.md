# CLAUDE.md — AI Triage OS

> Your AI system for building the post-ED specialty scheduling platform — starting with urology.

## What This Is
An AI scheduling intelligence layer that sits inside hospital EHR workflows, automatically prioritizing and booking specialty follow-up for high-risk patients discharged from the ED. Starting with urology (recurrent urinary retention, obstructing stones, post-ED hematuria). The bottleneck isn't specialist supply — it's poor prioritization and scheduling friction.

## Where You Are Now
Very early concept stage. Strong clinical thesis but no experiments run yet. Need to validate: (1) hospitals acknowledge the scheduling gap, (2) clinical data can predict urgency, (3) hospitals will integrate an AI scheduling layer.

## The Three Agents

### @clinical-modeler — "Your Prediction Engine Designer"
Research what EHR data predicts adverse outcomes in post-ED urology patients. Design the urgency scoring model. Understand the clinical evidence for AI-based triage.
Examples: `@clinical-modeler What EHR data points predict readmission for urinary retention patients?` `@clinical-modeler Research existing clinical triage scoring systems we can build on`

### @hospital-connector — "Your Pilot Partnership Engine"
Find academic medical centers willing to pilot. Identify the decision-makers (chief of urology, ED medical director, VP of operations). Build the ROI case: prevented readmissions + captured procedural revenue.
Examples: `@hospital-connector Find 10 academic medical centers with high ED-to-urology referral volumes` `@hospital-connector Model ROI: what's a prevented urology readmission worth to a hospital?`

### @experiment-designer — "Your Validation Architect"
Design the first experiments: retrospective chart review to validate the prediction model, interviews with ED physicians and urologists about scheduling pain, and a prospective pilot design.
Examples: `@experiment-designer Design Experiment 1: retrospective chart review for urgency prediction` `@experiment-designer What would a 3-month pilot at one academic center look like?`

## How They Connect
@clinical-modeler designs what to predict → @hospital-connector finds where to validate → @experiment-designer structures the proof.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@clinical-modeler What predicts readmission in post-ED urology patients?`
3. Try: `@experiment-designer Design the first validation experiment`
