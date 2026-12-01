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

## Publication and release

- Check the default branch, relevant PRs, tags, releases, assets, and workflow
  triggers before publishing. Continue matching work. If the requested result
  already exists, verify it and report the existing URL.
- Keep documentation-only changes on the default branch through the normal
  review process. Create a release when requested or when this repository's
  distribution process requires one. Preserve published tags. If a write times
  out, inspect the remote state before retrying.
- Run this repository's required checks on the candidate being delivered.
  Verify the actual user path. Open the rendered docs or demo, or download
  and run the published asset when the task includes a release.
- Lead public examples with the user, their decision, and a working result.
  Label fixtures, recorded observations, and measured outcomes. Link evidence
  for claims, preserve upstream credit, and review public files and assets
  for confidential material and credentials.
