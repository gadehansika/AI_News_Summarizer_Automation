# AI News Summarizer & Automation Workflow

An automated AI-powered news summarization workflow built using **n8n, Google Gemini, and RSS feeds**. It collects the latest AI and technology news, combines the articles, generates concise summaries using a Large Language Model (LLM), and delivers the summarized news directly to Gmail.

##  Project Overview

Keeping up with the latest developments in Artificial Intelligence and technology can be time-consuming. This workflow automates the process by collecting news articles from RSS feeds, processing the content with Google Gemini, and sending a summarized news update through email.

##  Workflow Process

1. **Schedule Trigger:** Starts the workflow automatically based on the configured schedule.
2. **AI News Feed:** Fetches the latest news articles from an AI news RSS source.
3. **RSS Feed & RSS Read:** Retrieve news articles and their available content from configured RSS sources.
4. **Data Merger:** Combines the incoming news data into a single workflow.
5. **Data Aggregator:** Organizes the collected news items for further processing.
6. **Basic LLM Chain:** Sends the collected news content to Google Gemini to generate concise and readable summaries.
7. **Gmail Integration:** Automatically sends the summarized news to the configured email address.

##  Technologies Used

- **n8n** – Workflow automation platform
- **Google Gemini** – AI-powered news summarization
- **RSS Feeds** – News collection
- **Large Language Models (LLMs)** – Text processing and summarization
- **Gmail API / Gmail Integration** – Email delivery

##  Key Features

- Automated news collection through RSS feeds.
- AI-powered summarization using Google Gemini.
- Combines news from multiple feed nodes.
- Scheduled workflow execution.
- Automatic email delivery through Gmail.
- Reduces the time required to follow the latest AI and technology updates.

##  Workflow Architecture

Schedule Trigger → RSS News Collection → Data Merger → Data Aggregator → Basic LLM Chain (Google Gemini) → Gmail

##  Requirements

- An n8n account or self-hosted n8n instance.
- Google Gemini API credentials.
- Gmail credentials configured in n8n.
- Valid RSS feed URLs.

##  How to Use

1. Set up an n8n account or open your existing n8n instance.
2. Import the workflow into n8n, if the workflow JSON file is available.
3. Configure the RSS feed URLs.
4. Connect your Google Gemini credentials.
5. Configure Gmail credentials and the recipient email address.
6. Set your preferred schedule in the Schedule Trigger.
7. Execute the workflow and verify the summarized news email.

##  Project Objective

To build a practical Generative AI application that combines workflow automation, RSS-based information retrieval, and LLM-powered summarization to make staying updated with AI news easier and more efficient.

##  Author

**Gade Hansika**  
Aspiring Generative AI Engineer

[GitHub](https://github.com/gadehansika) 
[LinkedIn](https://www.linkedin.com/in/gade-hansika/)