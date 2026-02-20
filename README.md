# AI Solution Design Document (SDD) Generator Skill

This repository contains a reusable AI Skill specifically designed to fully automate the creation of Solution Design Documents (SDD), mapping business and technical requirements into structured Markdown and professionally formatted Microsoft Word (`.docx`) deliverables.

## Included Files
- `SKILL.md`: The core AI instruction set directing the Agent on how to discover requirements, generate Mermaid.js System Architecture & Sequence diagrams, and programmatically inject them into the Word document.
- `SDD Template.docx`: The organizational template. The Python scripts driven by the AI Skill will map all outputs directly into this file's specific layout (e.g., matching the `1. Executive Summary`, `2. Solution Overview`, etc. headings and strictly compressing images to 5.0 Inches width).

## Usage
Simply drop this repository into your working directory and prompt your AI Assistant:
> *"Create an SDD using the AI Solution Design Document (SDD) Generator."*

## Requirements
- `python-docx`
- `requests`
(The Agent is instructed to proactively install these dependencies if missing).
