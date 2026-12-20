
# Smart Lead Management System

An AI-powered workflow that automates customer enquiry processing, classification and sales follow-up preparation.

## Business Problem

Startups often spend considerable time manually reviewing, categorising and responding to incoming customer enquiries.

## Solution

Built an automated workflow that captures enquiries, classifies them using AI, stores structured records and generates personalised email drafts for sales leads.

## Workflow Architecture

Google Forms → Google Sheets → Make AI Toolkit → Processed Lead Database → Conditional Filter → Gmail

## Technology Stack

- Make.com
- Make AI Toolkit
- Google Forms
- Google Sheets
- Gmail

## Key Features

- Automated enquiry collection
- AI-powered lead classification
- Centralised lead database
- Conditional sales follow-up
- Personalised email drafts with human approval
- Scheduled workflow execution

## Technical Challenge

The AI module returned category names along with their descriptions inside an array, causing the sales filter to fail.

I diagnosed the issue through execution logs, extracted the first array element and implemented prefix-based text filtering.

## Business Value

- Reduces repetitive data entry
- Helps teams identify sales opportunities
- Streamlines enquiry management
- Prepares follow-up communication for human review


## Project Demonstration

### Automation Workflow
![Workflow](workflow.png)

### Processed Lead Database
![Database](database.png)

### Automated Follow-up Draft
![Email Draft](email-draft.png)


## Project Status

Functional prototype tested using fictional customer enquiries.

Real-world time savings and classification accuracy have not yet been measured.
