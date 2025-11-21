# Assignment: Ease.Apply and Infiltrator.ai Technical Evaluation

### Full-Stack + AI + Systems Thinking Assessment

## Overview

This assignment evaluates your skills across full-stack development, API integration, prompt engineering, and basic device telemetry. It is designed around two of our internal products:

* Ease.Apply – an AI-native system for resume and job-description alignment.
* Infiltrator.ai – a device-integrity and telemetry framework.

You are required to complete two implementation tasks, answer conceptual questions, and submit your results via GitHub and a summary document.

An OpenAI API key will be provided to you. API usage is restricted to 5 USD. Efficient prompt design is part of the evaluation.

---

# Part A: Ease.Apply Mini Task (AI + Backend)

### Objective

Build a small system that accepts a user’s resume text and a job description, processes them using the provided OpenAI API key, and returns:

1. Key skills extracted from both texts
2. Skill overlap and mismatch
3. A score between 0–10 representing alignment
4. Three lines from the resume that best match the job description
   (Only lines from the input resume; no hallucination)

### Requirements

* A simple backend (Node.js, Python, or Go) with one endpoint:
  `POST /match-resume`
* A frontend (React, Next.js, or plain HTML/JS) where the user pastes the resume and JD.
* Backend must call OpenAI efficiently to stay within the 5 USD limit.
* Output must be displayed on the frontend clearly.
* You may use embeddings or GPT-based reasoning.

### Focus Areas

* Code organization and clarity
* Prompt efficiency
* Avoiding hallucinations
* Clean user flow
* Effective API usage

---

# Part B: Infiltrator.ai Mini Telemetry Task (Local Script)

### Objective

Create a local script or service that collects basic telemetry from the user’s device:

* Current RAM usage
* Current CPU usage
* Number of running processes
* Number of open network ports

The output may be displayed in a CLI table or a small local webpage.

### Requirements

* Works on macOS or Windows
* Use built-in OS utilities or lightweight libraries
* Must include a function:
  `getSystemSnapshot() → { memory, cpu, processes, ports }`
* Include two screenshots in your GitHub repository:

  1. Script running
  2. Output display

---

# Part C: Written Questions (Short, Own Words Only)

Write your answers in a PDF document. Each answer should be 3–6 lines.
Do not use AI tools for these answers.

### AI and Product Questions

1. Why does resume–JD alignment require careful prompt engineering?
2. How would you avoid hallucination when selecting matching resume lines?
3. With a 5 USD OpenAI limit, how would you minimize API usage?

### Full-Stack and System Design Questions

4. How would you design a scalable database schema for resumes and rate-limit your API?
5. How would you modularize a multi-agent system so each agent can be deployed independently?

### Security and Ethics Questions

6. What boundaries must device-monitoring tools respect to avoid privacy violations?
7. Propose one idea to make Infiltrator.ai more trustworthy to candidates.

---

# Deliverables

### 1. GitHub Repository

Your repository must contain:

* `/backend` folder
* `/frontend` folder
* `/infiltrator-script` folder
* `README.md` with setup instructions
* Screenshots of Ease.Apply output
* Screenshots of Infiltrator.ai telemetry script output

### 2. PDF Summary

Include:

* A brief explanation of your implementation
* Answers to all written questions
* Optional: screenshot of your OpenAI usage panel
* Time spent on the assignment

### 3. Submission Email

Send an email to: `anshul.yadav@infiltrator.ai`

Include:

* GitHub link
* PDF attachment
* Subject: `Assignment Submission – <Your Name>`

---

# Final Instructions for Candidates

### Allowed

* Use the provided OpenAI API key
* Use AI tools only for debugging
* Use minimal, clean libraries
* Ask clarifying questions if needed

### Not Allowed

* Do not use AI to write the conceptual answers
* Do not exceed the API cost limit
* Do not copy templates or boilerplate code without understanding
* Do not hallucinate output based on resume content

### Quality Expectations

Your code should reflect production-level habits:

* Clear folder structure
* Proper error handling
* No hardcoded API keys
* Use environment variables
* Meaningful comments
* Clean, readable logic
* Minimal but functional UI

---

# Evaluation Criteria

Your submission will be evaluated on:

1. Code quality and structure
2. Logical reasoning
3. Prompt efficiency and accuracy
4. Clean implementation of telemetry task
5. Completeness of deliverables
6. Originality and clarity in written answers
