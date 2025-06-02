# n8n Custom LangChain Node Setup

This repository contains the custom LangChain node for n8n, specifically designed to enable **Window Buffer Memory** functionality within your n8n workflows.

## Overview

The custom LangChain node provides enhanced memory buffer capabilities that allow you to store conversational or workflow context over multiple executions. This is especially useful for use cases such as chatbots, AI agents, or any multi-step process that needs to remember previous interactions.

## Airtable Integration

In addition to managing memory buffers in n8n, this setup supports storing and retrieving buffer data in **Airtable**. This allows you to:

- Persist conversation history or workflow state externally.
- Easily query and manage stored context data.
- Build powerful automations that combine LangChain AI with Airtable's flexible database.

## Installation

To install the required package for this custom node, run:

```bash
npm install @n8n/n8n-nodes-langchain
README_v2.md

