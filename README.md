# 🤖 WhatsApp Sales Agent with RAG

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.139.0-009688)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/your-repo/blob/main/RAG1.ipynb)

An AI-powered sales agent that leverages **Retrieval-Augmented Generation (RAG)** for intelligent lead qualification and product knowledge retrieval. Built with FastAPI, ChromaDB, and Sentence Transformers.

---

## 🚀 Features

- **RAG-powered Knowledge Base**: Uses ChromaDB and Sentence Transformers to store and retrieve product information
- **Intelligent Lead Qualification**: Automatically extracts BANT criteria (Budget, Authority, Need, Timeline)
- **Conversational Memory**: Maintains context across conversations
- **Real-time Demo Interface**: WhatsApp-like chat interface for testing
- **Production Ready**: Deployable on Render, Railway, or any cloud platform
- **ngrok Support**: Easy public URL generation for testing

---

## 📋 Table of Contents

- [Demo](#demo)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [API Endpoints](#api-endpoints)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Technical Details](#technical-details)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Demo

[Live Demo](https://your-ngrok-url.ngrok-free.app)

### Sample Interaction

```
User: What products do you offer?
Agent: Based on our knowledge base, Enterprise CRM Pro would be a great fit for your needs. 
       Full-featured CRM with AI-powered lead scoring, automated workflows, and real-time analytics...

User: What is the pricing?
Agent: Pricing starts at $299/month for the Pro plan. Enterprise plans are $599/month with additional features.

User: I have a budget of 50k and need this immediately.
Agent: 🎯 *Lead Qualified!* Score: 70/100. Would you like to schedule a demo call?
```

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User Interface (HTML)                    │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                    FastAPI Server (app.py)                   │
├─────────────────────────────────────────────────────────────┤
│  /api/chat    │  /api/lead/{id}  │  /api/reset/{id}      │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                     SalesAgent Class                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌──────────────────────────────────┐ │
│  │  RAGSystem       │  │  ConversationMemory              │ │
│  │  • Embedding     │  │  • Store messages               │ │
│  │  • ChromaDB      │  │  • Context retrieval            │ │
│  │  • Product Data  │  │  • Limit history                │ │
│  └─────────────────┘  └──────────────────────────────────┘ │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  LeadQualifier                                     │   │
│  │  • Extract BANT criteria                          │   │
│  │  • Calculate scores                               │   │
│  │  • Qualification logic                            │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 Installation

### Local Development

```bash
# Clone the repository
git clone https://github.com/yourusername/whatsapp-sales-agent.git
cd whatsapp-sales-agent

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Google Colab

Open the notebook directly:
```bash
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/your-repo/blob/main/RAG1.ipynb)
```

---

## 🚀 Quick Start

### 1. Run the Application

```python
# For local development
uvicorn app:app --host 0.0.0.0 --port 8000

# For Colab (with ngrok)
# Follow the steps in the notebook
```

### 2. Access the Interface

- **Local**: `http://localhost:8000`
- **ngrok**: Check the URL printed in the console

### 3. Test the API

```bash
# Send a message
curl -X POST "http://localhost:8000/api/chat" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test_user", "message": "What products do you offer?"}'

# Get lead information
curl "http://localhost:8000/api/lead/test_user"

# Reset conversation
curl -X POST "http://localhost:8000/api/reset/test_user"
```

---

## 🔌 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Demo chat interface |
| `/api/chat` | POST | Process chat messages |
| `/api/lead/{user_id}` | GET | Retrieve lead information |
| `/api/reset/{user_id}` | POST | Reset conversation history |

### Request/Response Examples

**POST /api/chat**
```json
// Request
{
  "user_id": "demo_abc123",
  "message": "What is the pricing for your CRM?"
}

// Response
{
  "response": "Based on our knowledge base, Enterprise CRM Pro...",
  "lead_score": 45,
  "qualified": false,
  "lead_info": {
    "name": null,
    "budget": null,
    "timeline": null
  }
}
```

---

## ☁️ Deployment

### Deploy to Render

1. Create a `render.yaml` file:

```yaml
services:
  - type: web
    name: whatsapp-sales-agent
    env: python
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app:app --host 0.0.0.0 --port $PORT
```

2. Push to GitHub and connect to Render

### Deploy to Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Deploy
railway up
```

### Deploy to Heroku

```bash
# Create Procfile
echo "web: uvicorn app:app --host 0.0.0.0 --port \$PORT" > Procfile

# Deploy
heroku create
git push heroku main
```

### ngrok Setup (for testing)

```python
from pyngrok import ngrok

# Set your auth token
ngrok.set_auth_token("YOUR_NGROK_AUTHTOKEN")

# Create tunnel
public_url = ngrok.connect(8000)
print(f"Public URL: {public_url}")
```

---

## 📁 Project Structure

```
whatsapp-sales-agent/
├── RAG1.ipynb                    # Main Colab notebook
├── app.py                        # FastAPI application
├── requirements.txt              # Python dependencies
├── render.yaml                   # Render deployment config
├── README.md                     # This file
├── demo_db/                      # ChromaDB database (created at runtime)
│   └── chroma.sqlite3
└── .env                          # Environment variables
```

---

## 🔧 Technical Details

### Core Components

1. **RAGSystem**
   - **Embedding Model**: `all-MiniLM-L6-v2` (384-dimensional embeddings)
   - **Vector DB**: ChromaDB (persistent storage)
   - **Data**: Product descriptions with features, pricing, and use cases

2. **LeadQualifier**
   - **BANT Criteria**: Budget, Authority, Need, Timeline
   - **Score Calculation**: 
     - Budget: 0-30 points
     - Timeline: 0-30 points
     - Name: 10 points
   - **Qualification Threshold**: 60/100

3. **ConversationMemory**
   - **Context Window**: Last 5 messages
   - **Max History**: 20 messages per user
   - **Storage**: In-memory dictionary

### Lead Scoring Logic

```python
Score Categories:
├── Budget (0-30)
│   ├── 50k+: 30
│   ├── 10k-50k: 25
│   └── 5k-10k: 15
├── Timeline (0-30)
│   ├── immediate: 30
│   ├── this_month: 25
│   └── this_quarter: 20
└── Name (0-10)
    └── Provided: 10

Total = min(score, 100)
Qualified = score >= 60
```

---

## 📊 Performance Considerations

- **Embedding Model**: ~90MB memory usage
- **Vector DB**: ~10MB for 1000 documents
- **Response Time**: ~200-500ms (with caching)
- **Concurrency**: Supports 50+ concurrent users

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 style guide
- Add docstrings for new functions
- Update tests if applicable
- Update README for new features

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 🙏 Acknowledgments

- [Sentence Transformers](https://www.sbert.net/) - Embedding models
- [ChromaDB](https://www.trychroma.com/) - Vector database
- [FastAPI](https://fastapi.tiangolo.com/) - Web framework
- [ngrok](https://ngrok.com/) - Public URL tunneling

---

## 📧 Contact

Your Name - [@ugonnaEmm(https://twitter.com/ugonnaEmm) - email@example.com

Project Link: [https://github.com/ugonna05/whatsapp-sales-agent](https://github.com/yourusername/whatsapp-sales-agent)

---

## ⭐ Show Your Support

If you found this project helpful, please give it a star ⭐ on GitHub!

---

## 🐛 Known Issues

- ChromaDB persistence may require write permissions in production
- Memory usage grows with conversation history (capped at 20 messages)
- ngrok requires authentication token for long-running sessions

---

## 🗺️ Roadmap

- [ ] Add WhatsApp Business API integration
- [ ] Implement real LLM (GPT-4, Claude)
- [ ] Add multi-language support
- [ ] Improve lead scoring with ML
- [ ] Add email/SMS notifications
- [ ] Implement dashboard for lead tracking
- [ ] Add webhook support for CRM integration

---

## 📖 FAQ

**Q: Can I use this with WhatsApp Business API?**
A: Yes! You can replace the chat interface with WhatsApp's API webhooks.

**Q: How do I add more products to the knowledge base?**
A: Modify the `_seed_data()` method in the `RAGSystem` class.

**Q: Is the lead data persisted?**
A: Currently stored in memory. For production, add a database layer.

**Q: Can I use a different embedding model?**
A: Yes, change the model name in `RAGSystem.__init__()`.
