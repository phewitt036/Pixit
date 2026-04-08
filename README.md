# Pixit — Screenshot to Spreadsheet for Gig Workers

**Live at:** [usepixit.com](https://usepixit.com)

## The Problem

Uber and DoorDash don't give drivers easy access to structured trip data. Every trip summary lives inside a screenshot — no export, no history, no way to track earnings in detail without manually logging every trip. For drivers trying to track income, mileage, tips, and platform performance, that's a real gap.

## What I Built

Pixit is a web app that turns gig platform screenshots into structured data records. Upload a screenshot from Uber or DoorDash, and Pixit extracts the trip details and pushes them to either Salesforce or Google Sheets — depending on what the user has configured.

It started as a personal tool for my own income tracking and evolved into a multi-user SaaS product with a public landing page, waitlist, and plans to generalize into a broader "screenshot to CRM" product for gig workers and freelancers.

## Tech Stack

- **Backend:** Node.js / Express, PM2-managed
- **AI Extraction:** Claude Haiku (vision) — reads and parses screenshot content
- **Database:** SQLite — stores upload history per user
- **Auth:** Multi-user login with bcrypt + express-session
- **Outputs:** Google Sheets (via service account) or Salesforce (via sf CLI)
- **Infrastructure:** Raspberry Pi 5 (16GB), Cloudflare Tunnel for public HTTPS
- **Email:** Gmail SMTP for waitlist confirmation (hello@usepixit.com)
- **Waitlist:** Google Sheets storage + landing page email capture

## Features

- Upload any Uber or DoorDash earnings screenshot
- AI extracts structured fields: base fare, tips, miles, time, surges, promotions
- Per-user configurable extract fields and prompts
- Output to Salesforce (creates `Income_Record__c` objects) or Google Sheets
- Rate limiting to control API costs
- Upload history dashboard per user
- Public marketing landing page with waitlist signup

## How It Connects to Salesforce

When a user's output is configured for Salesforce, Pixit calls the sf CLI to create a new `Income_Record__c` record in their org with all extracted trip fields mapped to custom fields. This closes the loop between a screenshot on a phone and a live Salesforce record — no manual data entry.

## What I Learned

- Deploying a Node.js app to production on home hardware via Cloudflare Tunnel
- Multi-user auth patterns (session management, bcrypt password hashing)
- Integrating Claude's vision API for structured data extraction
- Connecting a web app to Salesforce via CLI authentication
- Iterative product development — this went from a local-only tool to a public SaaS product through incremental additions

## Status

Live and actively evolving. Stripe + Supabase identified as the path forward for payments and managed auth as the product scales.
