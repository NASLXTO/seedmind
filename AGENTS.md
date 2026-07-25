# AGENTS.md

# SeedMind Repository Guidelines

## Project Overview

This repository contains the source code of SeedMind.dev, a personal AI
engineering research blog.

Built with:

-   Hugo Static Site Generator
-   PaperMod Theme
-   Markdown Content
-   GitHub Repository
-   Cloudflare Pages Deployment

The purpose of this site is to document:

-   LLM Agent architecture
-   AI system design
-   Local LLM deployment
-   Document AI
-   Quantitative research systems
-   Engineering experiments

## Core Principles

### Content First

The primary purpose of this repository is knowledge preservation.

When modifying this repository:

-   Preserve original research ideas.
-   Improve clarity of technical content.
-   Maintain professional engineering style.
-   Avoid unnecessary rewriting.

Articles should emphasize:

-   Problem definition
-   Background analysis
-   System architecture
-   Design decisions
-   Trade-offs
-   Implementation details
-   Lessons learned

## Repository Structure

    seedmind/

    ├── AGENTS.md
    ├── hugo.toml
    ├── content/
    │   └── posts/
    ├── static/
    │   └── images/
    ├── themes/
    │   └── PaperMod/
    └── README.md

## Hugo Rules

Main configuration:

    hugo.toml

Do not modify Hugo configuration unless necessary.

Before changing:

-   theme settings
-   URL settings
-   build settings
-   output settings

verify impact on Cloudflare Pages deployment.

## Article Rules

Articles must be Markdown.

Location:

    content/posts/

File naming:

Use lowercase kebab-case.

Examples:

    llm-agent-self-improvement.md
    dynamic-workflow-agent.md
    local-llm-deployment.md

Every article should include front matter:

``` yaml
---
title: "Article Title"
date: YYYY-MM-DD
draft: false
tags:
  - AI
  - Agent
categories:
  - Research
---
```

## Writing Style

Prefer:

-   Engineering analysis
-   First principles reasoning
-   Architecture diagrams
-   Code examples
-   Experiments

Avoid:

-   Marketing language
-   Unsupported claims
-   Excessive AI hype
-   Generic descriptions

## Images

Store images in:

    static/images/

Do not commit:

-   Model weights
-   Dataset files
-   Private documents
-   API keys
-   Large binaries

## Mermaid Diagrams

Prefer Mermaid for architecture diagrams.

Example:

``` mermaid
graph TD
User --> Router
Router --> LLM
LLM --> Tools
Tools --> Memory
```

## Theme Rules

Current theme:

    PaperMod

Do not directly modify:

    themes/PaperMod/

Prefer customization through:

    layouts/
    assets/
    static/
    hugo.toml

## Deployment Rules

Deployment platform:

    Cloudflare Pages

Build configuration:

    Build command:
    hugo --minify

    Output directory:
    public

Do not use:

    npm deploy
    wrangler deploy

This is a static Hugo site.

## Git Rules

Never commit:

    .env
    API keys
    private configuration
    customer data
    model weights

Use descriptive commit messages:

Good:

    add article about agent workflow architecture
    update Hugo configuration
    fix homepage layout

Avoid:

    update
    fix
    test

## AI Assistant Behavior Rules

When an AI agent modifies this repository:

1.  Understand existing architecture first.
2.  Do not rewrite large sections without approval.
3.  Preserve existing article style.
4.  Explain major changes.
5.  Prefer minimal modifications.
6.  Test Hugo build before completion.

Before finishing changes run:

    hugo --minify

The build must complete successfully.

## Future Direction

SeedMind aims to evolve into a personal AI research platform.

Potential areas:

    SeedMind

    ├── Articles
    ├── Open Source Projects
    ├── AI Experiments
    ├── Agent Frameworks
    └── Engineering Notes

The long-term goal is documenting the construction of intelligent
systems from first principles.
