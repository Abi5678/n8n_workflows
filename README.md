# n8n Application Tracker Workflow

An intelligent job application tracking system built with n8n that automatically extracts and organizes application details from job descriptions using AI.

## Overview

This workflow helps you track your job applications by automatically extracting key information from job descriptions you paste. Using Groq's AI model, it intelligently parses the text and stores structured data in a Google Sheet.

## Features

- 🤖 **AI-Powered Extraction**: Automatically extracts job details from unstructured text using Groq's GPT-OSS-120B model
- 📊 **Google Sheets Integration**: Stores application data in a structured spreadsheet
- 💬 **Chat Interface**: Simple chat-based input for job descriptions
- 📝 **Smart Data Parsing**: Extracts 7 key data points from each job posting

## Data Fields Extracted

The workflow extracts the following information:

1. **Job_Title** - The position title
2. **Company** - The hiring company name
3. **Date** - Application date (uses today's date if not specified)
4. **Method** - Application method (LinkedIn, Company website, etc.)
5. **Status** - Application status (defaults to "Applied/Reviewing")
6. **Follow_Up** - Follow-up requirements or notes
7. **Notes** - Summary of key role requirements

## Prerequisites

Before importing this workflow into n8n, you'll need:

1. **n8n Account**: n8n cloud or self-hosted instance
2. **Groq API Key**: Get your API key from [Groq](https://groq.com/)
3. **Google Sheets API**: Set up OAuth2 credentials for Google Sheets
4. **Google Sheet**: Create or use an existing Google Sheet (the workflow uses a specific sheet ID)

## Setup Instructions

### 1. Create a Google Sheet

1. Create a new Google Sheet with the following columns:
   - `Job_Title`
   - `Company`
   - `Date`
   - `Method`
   - `Status`
   - `Follow-Up`
   - `Notes`
   - `output`

2. Note your sheet ID from the URL (the long string between `/d/` and `/edit`)

### 2. Configure Credentials in n8n

#### Groq API
1. In n8n, go to Settings → Credentials
2. Add "Groq API" credential
3. Enter your Groq API key

#### Google Sheets
1. Add "Google Sheets OAuth2 API" credential
2. Complete the OAuth flow to authorize access to your Google account

### 3. Import the Workflow

1. In n8n, click "Import from File"
2. Upload the `Application_Tracker.json` file
3. Connect the credentials:
   - Assign your Groq credential to "Groq Chat Model"
   - Assign your Google Sheets credential to the Google Sheets node

### 4. Update Sheet Configuration

1. Open the "Append or update row in sheet1" node
2. Update the document ID with your Google Sheet ID
3. Adjust the sheet name if using a different tab

### 5. Activate the Workflow

1. Toggle the workflow to "Active"
2. Access the chat webhook URL provided by n8n

## Usage

1. Send a job description to the chat endpoint (webhook URL)
2. The AI agent extracts the key information
3. Data is automatically saved to your Google Sheet

### Example Input

```
Looking for a Senior Software Engineer at TechCorp.
Apply by January 15, 2024 through our website.
Remote position. Requires 5+ years experience in Python.
Competitive salary and benefits package.
```

## Workflow Architecture

The workflow consists of 4 main nodes:

1. **Chat Trigger** - Receives the job description input
2. **AI Agent** - Processes the input with system instructions
3. **Groq Chat Model** - Provides the AI language model
4. **Structured Output Parser** - Ensures output matches the required schema
5. **Google Sheets** - Writes data to the spreadsheet

## AI System Prompt

The workflow uses a specialized prompt to ensure accurate data extraction:

- Extracts Job Title and Company directly from text
- Uses today's date if no date is found
- Sets "N/A" for Method if unspecified
- Defaults Status to "Applied/Reviewing"
- Summarizes requirements in Notes field

## Customization

You can customize this workflow by:

- Modifying the system prompt in the AI Agent node
- Adjusting the schema in the Structured Output Parser
- Changing the Google Sheet columns and structure
- Adding additional data extraction fields

## Screenshot

![Workflow Screenshot](workflow-screenshot.png)

## Support

For issues or questions:
- Check the [n8n documentation](https://docs.n8n.io/)
- Review the [Groq API documentation](https://console.groq.com/docs)
- Google Sheets API documentation: [developers.google.com/sheets](https://developers.google.com/sheets)

## License

This workflow is provided as-is for personal and commercial use.

## Author

Created with n8n - Workflow automation made simple.

