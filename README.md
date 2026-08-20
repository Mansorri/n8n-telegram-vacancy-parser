# n8n Telegram Vacancy Parser

Hey there! This is one of my pet projects, an automated workflow built in n8n that collects new job openings, filters them out, and instantly pushes notifications straight to Telegram. I built this to stop wasting hours on manual daily check-ins.

## What it does:
* Gathers the latest posts: Automatically pulls fresh job listings from the target source.
* Smart filtering: Uses a custom code node to weed out anything irrelevant and keep only what matches the required tech stack or keywords.
* No spam: Checks if a vacancy has already been sent to avoid duplicate messages.
* Telegram delivery: Formats a clean card and shoots it directly into the chat.

## Tech Stack:
* n8n: The core engine for automation.
* JavaScript: Used in code nodes whenever visual blocks aren't enough for clean data parsing.
* Telegram Bot API: For instant mobile notifications.
* JSON: The export format of the workflow.

## How to run it:
If you want to test it out or use it yourself:
1. Download the My workflow.json file from this repository.
2. Open your n8n instance, click import, and upload this JSON.
3. Set up your Credentials, including your Telegram Bot token and Chat ID.
4. Flip the Active switch, and you are good to go.

## What is next on the roadmap:
* Integrate OpenAI to automatically summarize job descriptions and rate how well they match a resume.
* Store history and tracking data in Google Sheets for a clean personal database.
