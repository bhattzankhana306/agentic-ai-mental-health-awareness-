# Agentic AI for Mental Health Awareness & Suicide Prevention

## IBM University Engagement Project Submission

**Project Domain:** Healthcare

**Project Title:** Agentic AI for Mental Health Awareness & Suicide Prevention

**Developed By:** Dr. Zankhana Bhatt

**Technology Partner:** IBM

---

## 1. Introduction

Mental health awareness is an important aspect of overall well-being. Many individuals experience stress, anxiety, depression, and emotional challenges but may hesitate to seek support due to social stigma, lack of awareness, or limited access to reliable information.

This project proposes an Agentic AI-powered Mental Health Awareness and Suicide Prevention system using IBM watsonx.ai, IBM Granite models, and Langflow.

The system uses multiple specialized AI agents to provide mental health awareness, empathetic conversational support, knowledge-based responses, and guidance towards appropriate human assistance.

The solution is designed as an awareness and support tool and is not a replacement for qualified mental health professionals.

## 2. Project Objectives

- Promote mental health awareness and education.
- Provide empathetic and supportive conversations.
- Use Retrieval-Augmented Generation (RAG) to retrieve relevant information from trusted PDF documents.
- Generate context-aware responses using IBM Granite models.
- Encourage users to seek appropriate professional or human support.
- Develop a modular multi-agent AI architecture.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Langflow | Visual design and orchestration of multi-agent workflows |
| IBM watsonx.ai | AI model integration |
| IBM Granite | Natural language understanding and response generation |
| IBM Cloud | Cloud-based AI services |
| RAG | Knowledge-grounded information retrieval |
| Knowledge Base | Storage and retrieval of PDF knowledge resources |
| Parser | Processing retrieved knowledge |
| Prompt Template | Combining user questions with retrieved context |

## 4. System Architecture

The proposed solution consists of three specialized AI agents.

### Agent 1: Awareness & Education

- Provides general mental health awareness.
- Explains mental health topics.
- Shares educational information.
- Helps users understand common emotional and psychological challenges.

### Agent 2: Empathetic Support

- Provides supportive and empathetic responses.
- Uses retrieved knowledge from the PDF Knowledge Base.
- Generates context-aware responses.
- Encourages appropriate professional support.

### Agent 3: Human Support & Prevention

- Provides guidance towards appropriate human assistance.
- Encourages users to connect with trusted people and qualified professionals.
- Supports safe escalation when human intervention is needed.

## 5. Retrieval-Augmented Generation (RAG)

The project integrates a RAG pipeline to improve the relevance and reliability of AI-generated responses.

### Knowledge Base Ingestion

1. Upload PDF documents using the Read File component.
2. Extract document content.
3. Split the content into smaller text chunks using Split Text.
4. Configure chunk size and overlap.
5. Store the processed information in the Langflow Knowledge Base.

### Knowledge Retrieval

1. Receive the user's question through Chat Input.
2. Send the question to the Knowledge component in Retrieve mode.
3. Retrieve relevant information from the Knowledge Base.
4. Process retrieved information using the Parser.
5. Pass the context and user question to the Prompt Template.
6. Send the prepared prompt to Agent 2 for response generation.

### RAG Workflow

Chat Input → Knowledge Retrieval → Parser → Prompt Template → Empathetic Support Agent

## 6. Overall Workflow

Chat Input → Awareness & Education Agent → Empathetic Support Agent → Human Support & Prevention Agent → Chat Output

The Knowledge Base retrieval branch provides relevant PDF context to the Empathetic Support Agent.

## 7. Project Files

The repository contains the following project resources:

- **langflow/** – Exported Langflow workflow JSON.
- **documents/** – Supporting knowledge resources, where permitted.
- **problem_statement/** – Project problem statement document.
- **presentation/** – Project presentation.
- **screenshots/** – Langflow architecture screenshots.

## 8. How to Run the Project

1. Install and launch Langflow.
2. Configure IBM watsonx.ai credentials and the required model access.
3. Import the exported Langflow JSON file into Langflow.
4. Configure the required model and service connections.
5. Upload the required PDF documents to the Knowledge Base, if they are not already available.
6. Verify the Knowledge Base ingestion.
7. Run the Langflow application.
8. Enter a question through Chat Input.
9. Review the generated response through Chat Output.

**Note:** Credentials and external service configurations may need to be added again after importing the JSON workflow.

## 9. Novelty and Uniqueness

- Multi-agent collaboration for mental health awareness.
- RAG-based retrieval from project knowledge documents.
- Context-aware empathetic responses.
- Modular workflow using Langflow.
- Integration with IBM Granite models.
- Human-centered support and prevention approach.

## 10. Future Scope

- Multilingual support for English, Hindi, and Gujarati.
- Voice-enabled interaction.
- Integration of verified mental health support resources.
- Improved knowledge management and document updates.
- Consent-based human-support escalation.
- Further evaluation of retrieval accuracy and responsible AI behavior.

## 11. Responsible AI and Limitations

This project is intended for mental health awareness and general supportive guidance.

- It does not provide medical diagnoses.
- It does not replace professional counselling or treatment.
- AI-generated responses should not be treated as a substitute for qualified professional advice.
- Urgent situations require appropriate human assistance.
- User privacy, consent, and responsible data handling must be maintained.

## 12. Project Author

**Dr. Zankhana Bhatt**

IBM University Engagement Project

**Domain:** Healthcare

**Project:** Agentic AI for Mental Health Awareness & Suicide Prevention

---

## Acknowledgement

I sincerely acknowledge IBM University Engagement for providing the opportunity to explore emerging technologies and develop this Agentic AI-based solution using IBM Granite and IBM watsonx.ai.
