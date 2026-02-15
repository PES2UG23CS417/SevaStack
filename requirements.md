# SevaStack – Requirements Document

## 1. Problem Statement

Government schemes, scholarships, and skill-development programs in India are often difficult to access due to:

- Complex eligibility criteria
- Bureaucratic language in official documents
- Lack of personalized guidance
- Language barriers
- Low digital literacy

Citizens frequently do not know which schemes they are eligible for or how to apply.

SevaStack aims to build an AI-powered assistant that interprets public scheme documents and provides personalized, simplified, and multilingual guidance to users.

---

## 2. Objectives

The primary objectives of SevaStack are:

1. Provide personalized scheme recommendations.
2. Simplify complex government documents.
3. Enable multilingual access.
4. Offer explainable eligibility reasoning.
5. Ensure responsible AI usage with source grounding.

---

## 3. Target Users

- Students seeking scholarships
- Youth looking for skill development programs
- Citizens exploring government benefits
- Individuals with limited digital literacy

---

## 4. Functional Requirements

### 4.1 User Interaction
- Users should be able to ask queries in natural language.
- Users should be able to input basic profile details (age, education, income, state).

### 4.2 Scheme Retrieval
- System should retrieve relevant scheme documents from a curated dataset.
- System must ground responses in official documents.

### 4.3 AI Reasoning
- System should interpret user eligibility contextually.
- System should explain why a user is eligible or not eligible.

### 4.4 Multilingual Support
- System should support English and at least one regional language.

### 4.5 Transparency
- System must provide references to official sources.
- System must include a disclaimer about AI-generated guidance.

---

## 5. Non-Functional Requirements

- Low latency responses (<5 seconds)
- Scalable architecture
- Secure handling of user profile data
- Cost-efficient prototype deployment
- Responsible AI safeguards

---

## 6. Why AI is Necessary

Traditional rule-based systems cannot:

- Interpret ambiguous user queries
- Simplify complex legal text effectively
- Reason across multiple eligibility conditions dynamically
- Provide contextual explanations

SevaStack uses Retrieval-Augmented Generation (RAG) and large language models to enable intelligent reasoning and document-grounded responses.

---

## 7. Constraints

- Limited hackathon timeline
- Limited API usage budget
- Curated dataset scope (selected schemes only)

---

## 8. Assumptions

- Official scheme documents are available digitally.
- Users provide accurate profile information.
- LLM outputs can be grounded using retrieval mechanisms.
