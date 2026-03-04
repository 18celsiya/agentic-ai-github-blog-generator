# 🚀 Agentic AI Blog Generator

As I am starting to learn and build AI agents, I wanted to share my learning journey by creating an automated blog generation system. This project explores the **foundations of agentic AI** by building a multi-agent pipeline that researches, verifies, and generates educational blog content.

The system demonstrates how AI agents can collaborate to perform complex tasks such as web research, content validation, and simplified technical writing — and automatically publish the result to a live GitHub Pages blog.

---

## 🎯 Project Objective

Build a fully automated multi-agent system that:

- Takes a topic and subtopics as input  
- Researches information from the web  
- Validates factual correctness  
- Converts content into simple English  
- Formats a structured Markdown blog  
- Automatically publishes to GitHub Pages  

---

## 🧠 Key Concepts Covered

- Agentic AI workflows  
- Multi-agent collaboration  
- AI agent loop pattern  
- Planning, Memory, Tools, Execution  
- Tool-calling agents  
- Automated content pipelines  
- GitHub API automation  
- Markdown generation  
- Human-readable AI explanations  

---

## 🏗️ System Architecture

### 🤖 Agents

**1. Research Agent**  
- Searches the web for each subtopic  
- Collects relevant technical information  
- Returns structured research notes  

**2. Validation Agent**  
- Cross-checks facts  
- Removes inconsistencies  
- Ensures reliability of content  

**3. Writer & Publisher Agent**  
- Converts content into simple English  
- Structures the blog in Markdown  
- Calls GitHub publishing tool  
- Triggers automatic blog deployment  

---

## 🔧 Tools

### GitHub Push Tool

Responsible for:

- Creating/updating Markdown files  
- Authenticating via GitHub PAT  
- Committing blog posts  
- Triggering GitHub Pages rebuild  

---

## 🔄 End-to-End Workflow
User Input (Topic + Subtopics)
↓
Research Agent
↓
Validation Agent
↓
Writer & Publisher Agent
↓ (tool call)
GitHub Push Tool
↓
Blog stored in repo
↓
GitHub Pages updates live site



---

## 🛠️ Tech Stack

### Language
- Python

### Frameworks & Libraries
- CrewAI  
- LangChain (optional)  
- Requests  
- python-dotenv  

### Platform & Services
- GitHub  
- GitHub Pages  
- LLM API (OpenAI / Claude / compatible)  
- Web Search Tool  

---

---




