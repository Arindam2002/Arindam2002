## Hi, I'm Ari

AI engineer who started out on the backend, and got here mostly by picking up whatever nobody else wanted to touch. I like the unglamorous layer: APIs that stay up, queues that don't lose messages, and LLMs running on hardware you can physically kick instead of someone else's cloud. If it involves a GPU, a schema, or a dashboard full of metrics, I'm probably poking at it.

These days I'm building tools for myself, learning how big models are actually served and evaluated, and slowly turning "I read about it" into "I built it".

The longer version is on my site, [arindam2002.github.io](https://arindam2002.github.io).

## Day job

Senior software engineer at a Swedish-based logistics software company that handles customs declarations, where I look after most of the AI side and a fair bit of the backend. The main things I work on:

- **AI gateway**: a FastAPI gateway in front of our self-hosted Qwen models on vLLM. I led the move from rented cloud GPUs to our own hardware, and it has grown from 5 customers to 500+, at around 150K requests a month.
- **Document extraction**: reads the invoices and shipping documents customers send in, tens of thousands of pages a month, with an eval setup for testing model and prompt changes before they go live.
- **Agents in production**: an MCP server that lets our support team fix order data through Claude, signed in as themselves, plus headless Claude sessions that work through failed orders and alert support on Teams when they get stuck.
- **.NET backend**: the customs platform itself, plus the email pipeline that turns customer emails into shipment bookings.

## Writing

I like writing up what I learn. Three posts so far, on my [blog](https://arindam2002.github.io/archive/blog/) and on [Medium](https://medium.com/@arindamupadhyay2002):

- [A vLLM Deep Dive: How a Multimodal Cache Bug Froze Our Model Server](https://arindam2002.github.io/archive/blog/vllm-multimodal-cache-bug-deep-dive): every health check green, engine completely stuck.
- [Authorizing AI Agents, Part 1: The Borrowed Badge](https://arindam2002.github.io/archive/blog/authorizing-ai-agents-part-1-the-borrowed-badge): letting an agent change real systems through MCP while every change still has a person's name on it.
- [Authorizing AI Agents, Part 2: Wiring It Up](https://arindam2002.github.io/archive/blog/authorizing-ai-agents-part-2-wiring-it-up): the plumbing behind Part 1, one hop at a time, with code and diagrams.

## On the side

- **[freight-quoting-agent](https://github.com/Arindam2002/freight-quoting-agent)**: give it a freight forwarder's inbox and it works out which suppliers to ask for rates, then drafts the quote. I built it with no agent framework or agent SDK, just the model API and my own loop, tools, memory and evals, to see how agents really work underneath.
- **[TinyAgent](https://github.com/Arindam2002/TinyAgent)**: built alongside [*An Illustrated Guide to AI Agents*](https://ai-agents-book.com) by Maarten Grootendorst and Jay Alammar. The book builds an agent out of plain LLM calls, chapter by chapter, and this is my own version as I read, running on a local model. Still a work in progress that I chip away at for fun.

## Earlier tinkering

- **[KafkaLab](https://github.com/Arindam2002/KafkaLab)**: scratch space from when I sat down and learned Kafka properly instead of nodding along in meetings.
- **Sizzlr**: the canteen-ordering app that got us to the G20 Startup Expo. Flutter on the front, Node and MongoDB on Cloud Run behind it.

## Stack I actually use

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge)
&nbsp;
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
&nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
&nbsp;
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
&nbsp;
![vLLM](https://img.shields.io/badge/vLLM-1E1E2E?style=for-the-badge)
&nbsp;
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
&nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
&nbsp;
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
&nbsp;
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
&nbsp;
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
&nbsp;
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge)
&nbsp;
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)
&nbsp;
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
&nbsp;
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

## Say hi

[LinkedIn](https://linkedin.com/in/upadhyay-arindam) or arindamupadhyay2002@gmail.com. Always up for a chat, nerdy or not.
