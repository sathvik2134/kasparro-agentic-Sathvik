## Multi-Agent Content Generation System

---

## Problem Statement

Modern content platforms require scalable, consistent, and machine-readable product content. 
Manually creating FAQs, product descriptions, and comparison pages is error-prone, repetitive, 
and difficult to maintain at scale.

The problem addressed in this assignment is to design a **production-style agentic system** that:
- Consumes structured product data
- Automatically generates multiple types of content pages
- Maintains clean separation of responsibilities
- Produces machine-readable JSON outputs
- Operates through autonomous agents rather than a monolithic script

The focus is not on domain expertise or UI, but on **system design, automation, and agent orchestration**.

---

## Solution Overview

The proposed solution is a **multi-agent, template-driven content generation pipeline**.

The system uses independent agents, each responsible for a single task, coordinated through a 
deterministic workflow. Product data flows through agents that progressively transform raw input 
into structured content pages.

Key characteristics of the solution:
- Modular agents with single responsibility
- Message-driven data flow
- Reusable content logic blocks
- Template-based JSON generation
- Extensible and testable architecture

---

## Scope & Assumptions

### Scope
- The system operates only on the provided product dataset
- Three types of pages are generated:
  - FAQ Page
  - Product Description Page
  - Comparison Page
- All outputs are generated as clean JSON files
- The entire pipeline is executed through agents

### Assumptions
- No external data sources or research are used
- The comparison product is fictional but structured
- Content correctness is derived strictly from input data
- The system prioritizes architecture over linguistic richness

---

## System Design (Most Important)

### High-Level Workflow

```
Product Data (JSON Input)
        ↓
     ParserAgent
        ↓
   QuestionAgent
        ↓
   ContentAgent
        ↓
   Templates
        ↓
   JSON Outputs
```

### Agent Responsibilities

#### ParserAgent
- Accepts raw product JSON input
- Normalizes and validates the internal data model

#### QuestionAgent
- Generates categorized user questions
- Produces structured question data independent of presentation

#### ContentAgent
- Orchestrates data flow into multiple templates
- Contains no formatting or business logic

### Template Layer

Templates are responsible for:
- Defining required fields
- Applying formatting rules
- Producing machine-readable JSON

Generated outputs:
- `faq.json`
- `product_page.json`
- `comparison_page.json`

---

## Optional: Workflow Diagram Description

The workflow diagram illustrates:
- Linear agent execution
- Parallel template generation
- Clean separation of responsibilities

---

## Conclusion

This project demonstrates a scalable agentic automation system designed with real-world production principles, emphasizing modularity, clarity, and extensibility.

