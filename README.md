# 🤖 Agentic AI v2.0


---
## ✨ Features

* **Agentic Reasoning:** Powered by LangGraph to go beyond simple chat, allowing for multi-step agent logic.
* **Real-time Streaming:** Smooth, chunk-by-chunk message delivery.
* **Locked Viewport Design:**
    * **Anti-Flicker:** Global CSS resets prevent "white edges" or background peeking.
    * **Fixed Layout:** Uses `position: fixed` and `min-width: 0` to ensure the sidebar and header never move, even when wide tables stream in.
* **Internal Scroll Containers:** Tables and code blocks scroll *inside* chat bubbles to preserve layout integrity.
* **Thread Management:** Persistent history fetched via SQLAlchemy, using UUIDs for unique session tracking.

---

## 🚀 Tech Stack

### **Backend**
* **FastAPI:** High-performance Python framework for the API layer.
* **LangGraph:** Orchestrates complex agentic workflows and state management.
* **SQLAlchemy:** ORM for persistent conversation storage and thread history.
* **Pydantic:** Data validation and settings management.
* **MYSQL_DATABASE** for the  


### **Frontend**
* **React.js:** Component-based UI logic.
* **Tailwind CSS:** Utility-first styling for a sleek, responsive dark-mode interface.
* **React Markdown & Remark GFM:** High-fidelity rendering of AI responses, including tables and code.
* **Streaming API:** Utilizes JavaScript `ReadableStream` for real-time token delivery.


---


## 📐 Architecture & Layout

The system uses a decoupled architecture to ensure low-latency communication between the AI agent and the user interface.



### **Layout Containment Logic**
To prevent the "moving page" issue, we implemented a strict CSS containment strategy:
* **Root Lock:** The main container is locked to `100vh` and `100vw` with `overflow: hidden`.
* **Flex Containment:** The main chat area uses `min-width: 0` to prevent wide content (like long strings or tables) from pushing the sidebar off-screen.
* **Independent Scroll:** Only the `messageList` div is allowed to scroll, keeping the Header and Input Bar pinned.


---

## 🛠️ Setup & Installation

### **1. Backend (FastAPI + LangGraph)**
```bash
# Navigate to backend directory
cd backend

# Install dependencies
pip install fastapi uvicorn langgraph sqlalchemy pydantic

# Start the server
uvicorn main:app --reload
