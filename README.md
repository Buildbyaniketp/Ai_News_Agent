
# README.md

# AI News Agent

## Overview

The **AI News Agent** is an intelligent conversational workflow built in **n8n** that provides users with the latest developments in Artificial Intelligence. It combines multiple news sources, including RSS feeds and NewsAPI, and delivers summarized AI news through a chat interface.

The agent leverages **OpenAI GPT-5.1**, memory capabilities, external news sources, and email delivery to create a complete AI news assistant.

---

# Project Goal

Create an AI-powered assistant capable of:

* Fetching the latest AI news from multiple sources
* Summarizing and presenting news in a conversational format
* Maintaining short-term conversation memory
* Sending AI news summaries via email
* Demonstrating how AI Agents can be built inside n8n

---

# Expected Output

Users can:

* Ask for the latest AI news
* Receive summarized AI-related updates
* Get information aggregated from RSS feeds and NewsAPI
* Continue conversations with context retention
* Request news reports via email

Example:

**User:**

> What's happening in AI today?

**Agent:**

> Here are the top AI stories today:
>
> 1. OpenAI announces...
> 2. New AI research from MIT...
> 3. Major AI regulation updates...
>
> Would you like me to email this summary?

---

# Features

### AI-Powered Chat Interface

* Natural language conversations
* Context-aware interactions
* Powered by OpenAI GPT-5.1

### Multi-Source News Aggregation

Retrieves AI news from:

* MIT Technology Review
* Ars Technica
* ScienceDaily
* OpenAI Blog
* The Verge
* Towards Data Science
* NewsAPI

### Conversation Memory

Stores recent conversation history using:

* Buffer Window Memory

### Email Integration

Allows users to:

* Receive AI news reports
* Share news summaries
* Automate newsletter delivery

### Tool-Based Agent Architecture

The agent intelligently selects tools to:

* Read RSS feeds
* Query NewsAPI
* Send emails
* Perform reasoning

---

# Automation Architecture

```text
┌──────────────────────────────┐
│ Chat Trigger                 │
│ (User Message)               │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ AI Agent                     │
│ OpenAI GPT-5.1               │
└───────┬──────────┬───────────┘
        │          │
        │          │
        ▼          ▼
┌─────────────┐ ┌─────────────┐
│ RSS Reader  │ │ NewsAPI     │
│ Tool        │ │ HTTP Tool   │
└──────┬──────┘ └──────┬──────┘
       │               │
       └───────┬───────┘
               │
               ▼
      ┌────────────────┐
      │ AI Reasoning   │
      │ & Summarizing  │
      └───────┬────────┘
              │
              ▼
      ┌────────────────┐
      │ Email Tool     │
      │ Gmail          │
      └────────────────┘
```

---

# Workflow Components

## 1. Chat Trigger

**Node:** Chat Trigger

Purpose:

* Receives user messages
* Starts workflow execution
* Provides conversational UI

---

## 2. AI Agent

**Node:** LangChain Agent

Purpose:

* Coordinates all tools
* Understands user intent
* Generates responses
* Summarizes AI news

---

## 3. OpenAI Chat Model

**Node:** OpenAI Chat Model

Model:

```text
GPT-5.1
```

Responsibilities:

* Natural language understanding
* News summarization
* Email content generation

---

## 4. Memory Buffer

**Node:** Simple Memory

Purpose:

* Maintains conversation context
* Improves multi-turn interactions

---

## 5. RSS Feed Reader Tool

**Node:** RSS Feed Read Tool

Supported Feeds:

```text
https://www.technologyreview.com/c/artificial-intelligence/feed/

https://arstechnica.com/ai/feed/

https://www.sciencedaily.com/rss/computers_math/artificial_intelligence.xml

https://openai.com/blog/rss.xml

https://www.theverge.com/rss/artificial-intelligence/index.xml

https://towardsdatascience.com/feed
```

Purpose:

* Retrieves latest AI-related articles

---

## 6. NewsAPI Integration

**Node:** HTTP Request Tool

Endpoint:

```text
https://newsapi.org/v2/everything
```

Parameters:

```json
{
  "q": "AI",
  "language": "en",
  "pageSize": 20,
  "sortBy": "relevancy"
}
```

Purpose:

* Retrieves real-time AI news articles

---

## 7. Gmail Tool

**Node:** Gmail Tool

Purpose:

* Sends AI news summaries
* Delivers curated reports

Examples:

* Daily AI Digest
* Weekly AI Newsletter
* News Alerts

---

## 8. Think Tool

**Node:** LangChain Think Tool

Purpose:

* Internal reasoning
* Planning tool usage
* Improving response quality

---

# Setup Guide

## Step 1: Install n8n

Using Docker:

```bash
docker run -it --rm \
-p 5678:5678 \
-v ~/.n8n:/home/node/.n8n \
docker.n8n.io/n8nio/n8n
```

---

## Step 2: Import Workflow

1. Open n8n
2. Click **Workflows**
3. Click **Import from File**
4. Upload:

```text
AI News Agent.json
```

---

## Step 3: Configure OpenAI

Create credentials:

```text
Settings → Credentials
```

Add:

```text
OpenAI API Key
```

Connect credential to:

```text
OpenAI Chat Model
```

---

## Step 4: Configure NewsAPI

1. Create account at:

```text
https://newsapi.org
```

2. Generate API Key

3. Replace:

```text
X-Api-Key
```

with your own key.

---

## Step 5: Configure Gmail

Create OAuth credentials:

```text
Google Cloud Console
```

Enable:

```text
Gmail API
```

Connect OAuth credentials to:

```text
Send Email Node
```

---

## Step 6: Enable Public Chat

Open:

```text
When Chat Message Is Received
```

Ensure:

```text
Public = True
```

---

## Step 7: Activate Workflow

Click:

```text
Activate
```

The AI News Agent is now live.

---

# Environment Variables (Recommended)

```env
OPENAI_API_KEY=your_openai_key

NEWS_API_KEY=your_newsapi_key

GMAIL_CLIENT_ID=your_client_id

GMAIL_CLIENT_SECRET=your_client_secret
```

---

# Sample User Prompts

### Latest AI News

```text
What are today's biggest AI stories?
```

### Research Updates

```text
Any new AI breakthroughs this week?
```

### OpenAI News

```text
Show recent OpenAI announcements.
```

### Email Report

```text
Email me a summary of today's AI news.
```

---

# Security Considerations

### Remove Hardcoded API Keys

Before deployment:

* Delete any embedded API keys
* Store credentials securely in n8n

### Restrict Public Access

For production:

* Enable authentication
* Limit public exposure
* Use HTTPS

### Gmail Permissions

Grant only necessary scopes.

---

# JSON Workflow

The workflow can be imported directly from:

```text
AI News Agent.json
```

No structural modifications are required beyond credential configuration.

---

# Future Enhancements

* Daily scheduled AI newsletter
* Slack integration
* Microsoft Teams integration
* AI news sentiment analysis
* Trending topic detection
* Vector database for news history
* Personalized news recommendations
* Multi-language support
* AI stock and startup tracking

---

# Technology Stack

* n8n
* OpenAI GPT-5.1
* LangChain Agent
* NewsAPI
* RSS Feed Reader
* Gmail API
* OpenAI API
* Buffer Memory

---

# License

This workflow can be freely customized and extended for educational, research, and business automation purposes.
