<p align="center">
  <br />
  <br />
  <img src="./images/1.png" width="90%" />
</p>

<h1 align="center">✍️ AI Writing App</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.2-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-BuildingAI-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Nuxt-3-00DC82.svg?logo=nuxt.js&logoColor=white" alt="Nuxt 3">
  <img src="https://img.shields.io/badge/NestJS-E0234E.svg?logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/AI-Large%20Model-FF6B35.svg" alt="AI Model">
</p>

<p align="center">
  <a href="https://www.buildingai.cc/plugin" target="_blank"><strong>👉 Experience App Store Now</strong></a>
</p>

<p align="center">
  <strong>🚀 An intelligent writing assistant integrated into the BuildingAI platform, providing rich writing templates and diverse creative functions, enabling everyone to easily create high-quality copywriting content.</strong>
</p>

<p align="center">
  <em>Select writing templates, input creative requirements, and quickly generate professional copy. Supports continuation, expansion, rewriting, and other creative modes.</em>
</p>

<p align="center">
  <img src="./images/2.png" width="19%" />
  <img src="./images/3.png" width="19%" />
  <img src="./images/4.png" width="19%" />
  <img src="./images/5.png" width="19%" />
</p>

---

## 📖 Table of Contents
- [Interface Preview](#-interface-preview)
- [Product Introduction](#-product-introduction)
  - [What is AI Writing Application?](#what-is-ai-writing-application)
  - [Core Values](#core-values)
  - [Use Cases](#use-cases)
- [Features](#-features)
- [Technical Architecture](#-technical-architecture)
  - [Tech Stack](#tech-stack)
  - [Core Process](#core-process)
- [User Manual](#-user-manual)
  - [User Guide](#user-guide)
  - [Admin Console Configuration](#admin-console-configuration)
- [Credit System](#-credit-system)
- [FAQ](#-faq)

---

## 🖼️ Interface Preview

### Template Gallery

Browse rich writing templates and quickly find suitable creative tools by category.

<p align="center">
  <img src="./images/6.png" width="90%" />
</p>

### AI Writing Interface

After selecting a template, enter the writing interface, fill in creative requirements, and AI intelligently generates content.

<p align="center">
  <img src="./images/7.png" width="90%" />
</p>

---

## 🎯 Product Introduction

### What is AI Writing Application?

**BuildingAI Write** is an intelligent writing assistant integrated into the BuildingAI platform. It provides a rich library of writing templates. Users only need to select appropriate templates, fill in creative requirements, and quickly generate high-quality copywriting content. It supports multiple creative modes including initial generation, continuation, expansion, rewriting, and summarization to meet different writing needs.

The plugin connects to various large language models through BuildingAI's model binding system and implements **cost control** and **flexible billing** through the credit system.

### Core Values

| Value | Description |
|-------|-------------|
| ✍️ **Rich Templates** | Provides multi-category writing templates covering various copywriting scenarios |
| 🤖 **Intelligent Generation** | Based on large language models, generates high-quality content that meets requirements |
| 🔄 **Multiple Modes** | Supports initial generation, continuation, expansion, rewriting, summarization, and other creative modes |
| 📝 **Record Management** | Automatically saves creative history for easy review and secondary editing |
| 💰 **Cost Control** | Credit-based billing supporting various billing methods like per-use or per-word |

### Use Cases

- 📱 **Marketing Copy** - Product descriptions, slogans, promotional copy generation
- 📰 **Content Creation** - Article writing, press releases, blog content creation
- 💼 **Business Documents** - Business plans, work summaries, report writing
- 🎨 **Creative Writing** - Novels, poetry, scripts, and other creative content
- 📧 **Daily Writing** - Emails, notifications, announcements, and other daily documents

---

## ✨ Features

### Core Functions

| Function | Description | Notes |
|----------|-------------|-------|
| **Template Library** | Provides rich writing templates organized by category | Supports custom templates and categories |
| **AI Generation** | Intelligently generates copy based on templates and user input | Supports multiple large language models |
| **Multiple Creative Modes** | Initial generation, redo, continuation, expansion, rewriting, summarization | Meets different creative needs |
| **Creative Records** | Automatically saves generation history with editing and deletion support | Easy management and review |
| **Streaming Output** | Real-time display of generation process for enhanced user experience | Supports typewriter effect |
| **Ad Management** | Supports carousel ad display | Configurable ad content and links |

### Backend Operations Capabilities

| Function | Description |
|----------|-------------|
| 🎯 **Template Management** | Add/edit/delete writing templates, configure forms and prompts |
| 📂 **Category Management** | Manage template categories with sorting and status control |
| 🤖 **Model Binding** | Bind large language models for unified AI capability management |
| 💰 **Billing Configuration** | Configure billing methods and fees for initial generation and rewriting |
| 📊 **Record Management** | View all user creative records with filtering and management support |
| 📢 **Ad Management** | Manage homepage carousel ad content |

---

## 🛠 Technical Architecture

### Tech Stack

- **Frontend Framework**: Nuxt 3 + Vue 3 + TypeScript
- **UI Components**: BuildingAI UI Component Library
- **Backend Framework**: NestJS
- **Database**: PostgreSQL + TypeORM (Extension Entities)
- **AI Engine**: Through BuildingAI Model Binding System
- **Storage Service**: BuildingAI FileStorage (for template icons and other file storage)

### Core Process

#### Writing Generation Flow Chart

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as Frontend
    participant Backend as Backend
    participant AIModel as AI Model
    participant Storage as Storage

    User->>Frontend: 1.Select template/Fill creative requirements
    Frontend->>Backend: 2.Submit generation request (with template ID and user input)
    Backend->>Backend: 3.Validate user credit balance
    Backend->>Backend: 4.Create generation record (status=generating)
    Backend->>AIModel: 5.Call AI model to generate content
    AIModel-->>Backend: 6.Stream return generated content
    Backend->>Storage: 7.Save generation results
    Backend->>Backend: 8.Update record status, deduct credits
    Backend-->>Frontend: 9.Stream return generated content
    Frontend-->>User: 10.Real-time display of generation process and results
```

---

## 📱 User Manual

### User Guide

#### Step 1: Browse Template Gallery

Enter the "Writing Inspiration" page in BuildingAI frontend, which mainly includes:

- **Template Categories**: Display templates by different writing types
- **Template Search**: Quickly find needed templates through keywords
- **Carousel Ads**: Display recommended content and activity information

#### Step 2: Select Writing Template

Browse the template list and select a template suitable for your creative needs:

- View template names and descriptions
- Understand template use cases
- Click template to enter creative interface

#### Step 3: Fill Creative Requirements

Fill in relevant information according to template requirements:

- Fill in necessary information according to form prompts
- Provide detailed creative requirements and background
- Confirm the content is correct before submission

#### Step 4: View Generation Results

AI starts generating content, you can:

- **Real-time View**: Watch content generation process word by word
- **Wait for Completion**: View complete content after generation is finished
- **Save Records**: System automatically saves to creative records

#### Step 5: Follow-up Operations

After generation is complete, you can perform various operations:

- **Continue**: Continue creating based on existing content
- **Expand**: Expand content to be more detailed
- **Rewrite**: Recreate with different styles
- **Summarize**: Simplify and compress content
- **Redo**: Regenerate completely new content
- **Delete**: Delete unsatisfactory records

### Admin Console Configuration

Administrators can operate and configure the plugin in the console:

#### 1. Model Binding (Required)

Path: Console → Writing Inspiration → Configuration Management

- **Select Model**: Choose appropriate large language model
- **Ensure Model Availability**: Ensure selected model runs normally with sufficient quota

#### 2. Billing Configuration

Path: Console → Writing Inspiration → Configuration Management

You can set billing methods for different operations:

- **Initial Generation**: Choose per-use, free, or per-word billing
- **Rewrite Operations**: Separately set billing method for rewrite function
- **Suggestion**: Flexibly adjust billing strategy based on actual usage

#### 3. Template Management

Path: Console → Writing Inspiration → Template Management

Supports:

- Add/edit/delete writing templates
- Configure template forms and prompt instructions
- Set template status and sorting weight
- Upload template icons

#### 4. Category Management

Path: Console → Writing Inspiration → Category Management

Supports:

- Add/edit/delete template categories
- Set category status and sorting
- View number of templates associated with categories

#### 5. Creative Record Management

Path: Console → Writing Inspiration → Record Management

Supports:

- View all user creative records
- Filter by user, template, time, and other conditions
- Manage and delete records

#### 6. Ad Management

Path: Console → Writing Inspiration → Ad Management

Supports:

- Configure homepage carousel ads
- Set ad images and redirect links
- Manage ad display status

---

## 💰 Credit System

The plugin uses BuildingAI platform's credit system for billing, supporting flexible billing configuration:

| Operation Type | Billing Method | Description |
|----------------|----------------|-------------|
| Initial Generation | Per-use/Per-word/Free | Specific fees can be configured in backend |
| Rewrite Operations | Per-use/Per-word/Free | Rewrite function fees can be set separately |

---

## ❓ FAQ

### Q1: What to do if generation fails?

- ✅ Check if user has sufficient credit balance
- ✅ Check if correct AI model is bound in backend
- ✅ Confirm selected model runs normally with sufficient quota
- ✅ Try simplifying creative requirements or changing templates

### Q2: What creative modes are supported?

Currently supports 6 creative modes: initial generation, redo, continuation, expansion, rewriting, and summarization, meeting different creative needs.

### Q3: How to customize writing templates?

Administrators can add templates in backend template management, configure form fields and prompt instructions, and set template categories and status.

### Q4: How to choose billing method?

Supports per-use, per-word, and free billing methods, which can be flexibly configured in the backend according to actual business needs.

---

## 📄 License

This project is released under the BuildingAI License.

---

## 🤝 Contact Us

- **App Store Official Website**: [https://www.buildingai.cc/plugin](https://www.buildingai.cc/plugin)
- **Author**: buildingaiTeam

---

<p align="center">
  <strong>✍️ Let AI be your writing partner!</strong>
</p>
