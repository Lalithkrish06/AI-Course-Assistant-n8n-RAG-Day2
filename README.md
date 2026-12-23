# 🎓 AI Course Assistant — Intelligent Learning with n8n & RAG

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2002-6366F1?style=for-the-badge" alt="Day 02">
  <img src="https://img.shields.io/badge/AI-Agent-8B5CF6?style=for-the-badge" alt="AI Agent">
  <img src="https://img.shields.io/badge/Automation-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Technology-RAG-06B6D4?style=for-the-badge" alt="RAG">
  <img src="https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>A document-grounded AI study assistant that answers course questions using the student's own uploaded materials.</b>
</p>

---

## 📌 Project Overview

This project is **Day 2** of my four-day practical learning journey in **Agentic AI and n8n Workflow Automation**. It focuses on building an **AI Course Assistant** using **n8n** and **Retrieval-Augmented Generation (RAG)**.

The goal is an intelligent learning assistant that helps students understand their subjects by answering questions from their **own uploaded study materials**, instead of relying entirely on general AI knowledge.

Students upload their notes, then interact with the assistant through a chat interface. The assistant retrieves relevant passages from the documents and uses them to generate contextual, grounded answers.

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | AI Course Assistant |
| ⚙️ **Platform** | n8n |
| 🧠 **Technique** | Retrieval-Augmented Generation (RAG) |
| 💬 **Chat Model** | Google Gemini |
| 🔢 **Embeddings** | OpenAI Embeddings |
| 🗄️ **Vector Store** | In-Memory Vector Store |
| 📄 **Supported Files** | PDF, TXT, CSV |

---

## 🎯 Real-World Problem Statement

### AI Course Assistant

Build a learning assistant that answers course questions using supplied study materials.

**What it must do:**

- ✅ Accept questions about a subject
- ✅ Use provided notes or approved information
- ✅ Explain concepts clearly
- ✅ Offer useful study suggestions

**Main challenge:**

> Do not invent course rules or facts. If the supplied study materials do not contain the required information, the assistant must clearly say so instead of generating unsupported answers.

---

## 💡 Project Objectives

1. Develop an AI-powered educational assistant
2. Understand Retrieval-Augmented Generation (RAG)
3. Upload and process study documents
4. Integrate an in-memory vector store
5. Understand document embeddings and semantic retrieval
6. Integrate Google Gemini as the conversational AI model
7. Connect an AI Agent with a retrieval tool
8. Implement conversational memory
9. Generate answers based on retrieved course information
10. Provide useful study suggestions to students

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and AI orchestration |
| 🤖 **Google Gemini** | Conversational AI language model |
| 🔢 **OpenAI Embeddings** | Document embedding generation |
| 🗄️ **In-Memory Vector Store** | Store and retrieve document embeddings |
| 🔎 **RAG** | Retrieve relevant study information |
| 🧠 **AI Agent** | Process questions and generate responses |
| 💬 **Chat Memory** | Maintain conversational context |
| 📕 **PDF / TXT / CSV** | Supported study material formats |
| 📄 **JSON** | Workflow configuration and export |

---

## 🏗️ System Architecture

The project contains two major processes:

**1️⃣ Document Upload and Processing**
Students upload course materials through an n8n form. The documents are loaded, converted into embeddings, and inserted into the in-memory vector store.

**2️⃣ AI-Powered Question Answering**
Students ask questions through the chat interface. The AI Agent uses the `course_materials` retrieval tool to search for relevant information and generates an answer using Google Gemini.

### Workflow Architecture Diagram

```text
              STUDENT
                 |
                 v
       +-------------------+
       |  Upload Study     |
       |  Materials Form   |
       +-------------------+
                 |
                 v
       +-------------------+
       |  Default Data     |
       |  Loader           |
       +-------------------+
                 |
                 v
       +-------------------+
       | OpenAI Embeddings |
       +-------------------+
                 |
                 v
       +-------------------+
       | In-Memory Vector  |
       | Store - Insert    |
       +-------------------+
                 |
                 v
          DOCUMENTS STORED
                 |
                 |
       +-------------------+
       |   Student Chat    |
       |   Interface       |
       +-------------------+
                 |
                 v
       +-------------------+
       |     AI Agent      |
       +-------------------+
           /     |      \
          /      |       \
         v       v        v
    Gemini    Chat      Course
     Model    Memory   Materials
                        Retrieval
          \      |       /
           \     |      /
                 v
       +-------------------+
       | Context-Based AI  |
       | Answer            |
       +-------------------+
                 |
                 v
       +-------------------+
       | Explanation and   |
       | Study Suggestions |
       +-------------------+
                 |
                 v
               STUDENT
```

---

## ⚙️ Workflow Implementation — Step by Step

### 1️⃣ Upload Your File Here — Form Trigger

**Node Type:** Form Trigger

**Purpose:** Provides a form through which students upload their study materials.

**Configuration:**

| Setting | Value |
|---|---|
| Form Title | Upload study materials |
| Form Description | Select all course files together |
| Field Label | Study materials |
| Field Type | File |
| Accepted Formats | PDF, TXT, CSV |
| Required | Yes |

**How it works:**

1. The student opens the upload form.
2. Selects the required course documents.
3. Uploads the selected files.
4. The form triggers the workflow.
5. The uploaded files are passed to the document-processing stage.

---

### 2️⃣ Default Data Loader

**Node Type:** Document Default Data Loader

**Purpose:** Processes uploaded documents and prepares their content for the vector store.

**Configuration:** Data Type: `Binary`

**How it works:**

1. Receives the uploaded file data.
2. Reads the document content.
3. Prepares the content as documents for the AI workflow.
4. Passes the document data to the vector store.

---

### 3️⃣ Embeddings OpenAI

**Purpose:** Converts document content into numerical vector representations called **embeddings**. These help the system find information that is semantically related to a student's question.

**How it works:**

1. Receives document content.
2. Generates embeddings.
3. Supplies the embeddings to the vector store.
4. Uses the same embedding configuration during document retrieval.

> 💡 **Note:** The workflow uses **OpenAI for embeddings** and **Google Gemini for conversational responses**. They perform different roles.

---

### 4️⃣ Insert Data to Store — In-Memory Vector Store

**Node Type:** Vector Store In-Memory

**Purpose:** Stores the uploaded document information and its embeddings.

**Configuration:**

| Setting | Value |
|---|---|
| Mode | Insert |
| Memory Key | `vector_store_key` |
| Clear Store | Enabled |

**How it works:**

1. Receives processed documents.
2. Receives their embeddings.
3. Inserts the information into the vector store.
4. Makes the stored information available for retrieval.

> ⚠️ **Important:** Clear Store is enabled. A new upload clears the previous vector-store contents before inserting the new materials.

---

### 5️⃣ When Chat Message Received — Chat Trigger

**Node Type:** Chat Trigger

**Purpose:** Provides the chat interface through which students communicate with the AI Course Assistant.

**Initial Greeting:**

> Hi there! 👋
>
> My name is LalithKrish. How can I assist you today?

**How it works:**

1. The student opens the chat interface.
2. Enters a subject-related question.
3. The chat trigger receives the message.
4. Sends the question to the AI Agent.

---

### 6️⃣ AI Agent

**Node Type:** LangChain AI Agent

**Purpose:** Acts as the main intelligence and decision-making component. It receives student questions, uses the course-material retrieval tool, and generates answers based on the supplied information.

**Main responsibilities:**

- Understand student questions
- Search the course materials
- Retrieve relevant information
- Generate understandable explanations
- Provide useful study suggestions
- Avoid inventing unsupported course information

**System instructions:**

1. Search the `course_materials` tool before answering course questions.
2. Answer using retrieved course information.
3. Never invent course rules, dates, marks, or facts.
4. If the material does not support an answer, respond: *"The supplied material does not answer this."*
5. Suggest asking the instructor when information is unavailable.
6. Explain concepts in simple language.
7. Mention the source file or section when available.

**Answer format:** `Answer` → `Explanation` → `Study tip`

---

### 7️⃣ Query Data Tool — Vector Store Retrieval

**Node Type:** Vector Store In-Memory

**Purpose:** Allows the AI Agent to search the uploaded course materials.

**Configuration:**

| Setting | Value |
|---|---|
| Mode | Retrieve as Tool |
| Tool Name | `course_materials` |
| Memory Key | `vector_store_key` |
| Top K | 6 |

**How it works:**

1. Receives the student's question through the AI Agent.
2. Searches the stored document embeddings.
3. Retrieves up to six relevant results.
4. Returns the retrieved information to the AI Agent.
5. The AI Agent uses it to prepare its response.

---

### 8️⃣ Google Gemini Chat Model

**Purpose:** Provides the language-model capability required by the AI Agent.

**Configuration:** Model: `models/gemini-3.5-flash-lite`

**How it works:**

1. Receives the AI Agent's request.
2. Processes the retrieved course information.
3. Generates a natural-language response.
4. Returns the response to the AI Agent.

---

### 9️⃣ Chat Memory

**Node Type:** Window Buffer Memory

**Purpose:** Maintains conversational context so the assistant can understand follow-up questions.

**Configuration:** Context Window Length: `8`

**How it works:**

1. Maintains recent conversational context.
2. Helps understand follow-up questions.
3. Supports more natural conversations.
4. Uses a context window of eight messages.

---

## 🔄 Complete Workflow Execution

### 📤 Document Upload Process

1. Open the n8n workflow.
2. Open the study-material upload form.
3. Select PDF, TXT, or CSV files.
4. Submit the uploaded documents.
5. The Default Data Loader processes the files.
6. OpenAI Embeddings generates vector representations.
7. The In-Memory Vector Store inserts the document information.

### 💬 Student Question & Answer Process

1. Open the AI Course Assistant chat.
2. Enter a subject-related question.
3. The Chat Trigger receives the question.
4. The AI Agent processes the request.
5. The Query Data Tool searches the uploaded study materials.
6. Relevant information is retrieved.
7. Google Gemini generates the response.
8. Chat Memory maintains conversational context.
9. The student receives an explanation and study suggestions.

---

## 🧠 Key Concepts Learned

| Concept | Learning |
|---|---|
| 🤖 **AI Agent** | Understanding AI-driven task processing |
| 🔎 **RAG** | Connecting AI responses with external documents |
| 🔢 **Embeddings** | Converting text into numerical representations |
| 🗄️ **Vector Store** | Storing and retrieving document information |
| 📥 **Data Loader** | Processing uploaded documents |
| 🧭 **Semantic Search** | Finding relevant information by meaning |
| 💬 **Chat Trigger** | Receiving student questions |
| 🧠 **Chat Memory** | Maintaining conversational context |
| ✨ **Gemini** | Generating natural-language responses |
| 🧰 **AI Tool** | Connecting retrieval capabilities to an agent |

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">
  <img width="1641" height="972" alt="Screenshot 2026-12-23 231042" src="https://github.com/user-attachments/assets/3106853c-47a0-4439-9a66-b82fd1a7a8fe" />

</div>

<br>

### 🎬 Full Execution Demo

A complete walkthrough: uploading study materials, processing them into the vector store, and asking questions in the chat.



https://github.com/user-attachments/assets/071c02b0-017e-4656-ac0a-b03de1814145

---

## ⚠️ Important Technical Notes

- 🗄️ The workflow uses an **in-memory vector store**. Its contents are not persistent across instance restarts.
- 🔄 The **Clear Store** option means a new document upload replaces the previously stored materials.
- 🔎 The retrieval tool returns up to **six** relevant results.
- ✅ The AI Agent is instructed to answer from retrieved course information. This does not guarantee every answer is factually correct, so responses should still be checked.
- 🌐 The workflow has **public form and chat settings enabled**. Avoid uploading confidential documents or exposing sensitive information through public endpoints.
- 🔐 Configure API credentials securely in n8n. **Never publish API keys, OAuth tokens, or passwords on GitHub.**

---

## 🚀 Learning Outcomes

Through this hands-on implementation, I learned how to:

1. Build an AI-powered educational assistant using n8n
2. Accept study documents through an upload form
3. Process PDF, TXT, and CSV materials
4. Generate embeddings using OpenAI
5. Store and retrieve document information using a vector store
6. Integrate Google Gemini with an AI Agent
7. Connect retrieval tools with an AI Agent
8. Maintain conversational context using Chat Memory
9. Develop a document-based question-answering system
10. Apply source-grounded answering instructions to reduce unsupported responses

---

## 🔮 Future Improvements

- 🗄️ Add persistent vector database storage
- 🔐 Implement student authentication
- 📄 Support additional document formats
- 📎 Add document and source references in answers
- 🎯 Improve retrieval accuracy
- 📚 Add subject-wise document organization
- 🧠 Implement more advanced RAG techniques
- 📊 Add evaluation for answer accuracy and source relevance

---

## 👨‍🏫 Training Acknowledgement

| Role | Name |
|---|---|
| 🎓 **Trainer** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

This project was developed as part of my four-day practical learning journey in **Agentic AI and n8n Workflow Automation**. I would like to thank my trainer, Santhosh NC, for providing practical problem statements and guidance to explore AI Agents and workflow automation.

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🎓 AI Course Assistant — Day 02

**Upload. Ask. Learn.**

Built with ❤️ using n8n, RAG, Google Gemini & OpenAI Embeddings.

⭐ **Thanks for visiting!** ⭐

</div>
