# AI Career Content Engine

An end-to-end AI-powered content automation pipeline built for the Saudi
Arabian job market.

This system generates high-quality, SEO-optimized Arabic career blogs
with professional featured images and publishes them automatically to
WordPress.

------------------------------------------------------------------------

## Overview

This project automates the complete content production lifecycle:

-   Intelligent topic selection with duplication prevention\
-   Long-form Arabic SEO blog generation (1200+ words)\
-   Structured JSON output parsing and validation\
-   Photorealistic featured image generation\
-   WordPress `job_listing` post integration\
-   Controlled publishing (10 posts per day)\
-   Google Ads content quality alignment

The goal was to build a production-grade content engine rather than a
simple AI blog generator.

------------------------------------------------------------------------

## Architecture

The workflow is orchestrated using n8n and integrates multiple AI
services:

-   Gemini 2.5 Pro → Long-form structured blog generation\
-   Imagen 4 Ultra → Editorial-style image generation\
-   Custom Code Node → JSON validation and sanitization\
-   WordPress REST API → Automated publishing\
-   Cron Scheduler → Controlled daily execution

------------------------------------------------------------------------

## Core Features

### Intelligent Topic Diversification

-   Prevents repetition of recent blog titles\
-   Rotates across 20 predefined career categories\
-   Avoids structural title patterns\
-   Controls year usage (evergreen vs time-sensitive topics)

### SEO-Optimized Content Engine

-   Focus keyword enforcement\
-   Semantic keyword variations\
-   Proper HTML structure (h1, h2, h3, p, ul, li)\
-   Meta description generation\
-   Search intent alignment

### Editorial-Grade Image Generation

-   Photorealistic stock-style visuals\
-   Saudi professional context\
-   No generic AI illustrations\
-   Google Ads compliant image quality

### WordPress Automation

-   Custom post type: job_listing\
-   Featured image upload\
-   Metadata handling\
-   Draft and scheduled publishing support

### Execution Control

-   Cron-based scheduling\
-   Daily post limit enforcement\
-   Duplicate prevention logic\
-   Structured error handling

------------------------------------------------------------------------

## Workflow Pipeline

Cron Trigger\
→ Topic Validation & Duplication Check\
→ AI Blog Generation (Gemini 2.5 Pro)\
→ JSON Parsing & Cleaning\
→ Featured Image Generation (Imagen 4 Ultra)\
→ Image Upload\
→ WordPress Post Creation

------------------------------------------------------------------------

## Tech Stack

-   n8n -- Workflow orchestration\
-   Google Gemini 2.5 Pro -- LLM content generation\
-   Google Imagen 4 Ultra -- Image generation\
-   WordPress REST API -- Publishing integration\
-   JavaScript (Custom Nodes) -- Output validation and transformation

------------------------------------------------------------------------

## Purpose

This project demonstrates how AI, workflow automation, and structured
publishing systems can be combined to build scalable, production-level
content infrastructure.

It is designed for real-world deployment where quality control, SEO
compliance, and publishing consistency are critical.
