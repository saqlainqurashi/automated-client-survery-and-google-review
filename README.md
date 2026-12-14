# Automated Client Survey & Google Review System

An intelligent workflow automation solution that automatically collects customer feedback after property closings, analyzes customer experiences using AI, sends Google review invitations, and notifies the internal team when negative feedback requires attention.

The system uses n8n, SoftPro API, Mailchimp, Google Gemini, PostgreSQL, and Gmail to streamline the customer feedback and review management process.

🎯 Project Overview

The Automated Client Survey and Google Review System is designed to improve customer experience management by automating the feedback collection process after a property closing.

When a closing is completed in SoftPro, the system validates customer information and survey consent, prevents duplicate invitations, and sends an automated feedback survey.

Once the customer submits the survey, their responses are stored in PostgreSQL and analyzed using Google Gemini to determine the overall sentiment.

Eligible customers receive a neutral Google review invitation regardless of whether their feedback is positive, neutral, or negative. If negative feedback or potential issues are detected, the internal team receives an email notification for follow-up.

🚀 Key Features
Automated Closing Detection: Detects completed property closings through SoftPro webhooks.
Customer Validation: Validates customer details and closing records before initiating the workflow.
Consent Verification: Checks customer consent before sending feedback invitations.
Duplicate Prevention: Ensures customers do not receive duplicate survey invitations for the same closing.
Automated Survey Emails: Uses Mailchimp to send customer feedback invitations.
Survey Collection: Collects customer feedback through n8n Forms.
PostgreSQL Integration: Stores customer feedback, survey responses, closing records, and workflow activity.
AI Sentiment Analysis: Uses Google Gemini to classify feedback as Positive, Neutral, or Negative.
Google Review Invitations: Sends neutral review invitations to all eligible respondents, regardless of sentiment.
Negative Feedback Alerts: Automatically notifies the internal team when negative feedback or customer issues are identified.
Activity Tracking: Maintains records for monitoring survey responses, review invitations, and follow-up activities.
🔄 Workflow Architecture

The automation follows this process:

Closing Completed: SoftPro triggers a webhook when a property closing is completed.
Customer Validation: The workflow retrieves and validates customer and closing information.
Consent Verification: Checks whether the customer has consented to receive feedback emails.
Duplicate Check: Verifies whether a survey invitation has already been sent for the closing.
Survey Invitation: Updates the customer's Mailchimp contact information and sends a survey invitation.
Feedback Submission: The customer completes the survey using an n8n Form.
Database Storage: Survey responses and related closing information are saved in PostgreSQL.
AI Sentiment Analysis: Google Gemini analyzes the feedback and identifies its sentiment and potential issues.
Review Invitation: Eligible respondents receive a neutral Google review invitation regardless of sentiment.
Internal Notification: If negative feedback or an issue is detected, Gmail sends an alert to the relevant team member.
Reporting & Tracking: Feedback, invitations, and follow-up activities are stored for future reporting.
🛠️ Technology Stack
Technology	Purpose
n8n	Workflow automation and integration
SoftPro API	Completed closing notifications and customer information
Mailchimp	Customer contact management and survey emails
n8n Forms	Customer feedback collection
Google Gemini	AI-powered sentiment analysis
PostgreSQL	Database and activity tracking
Gmail	Internal notifications and alerts
📋 Main Requirements
1. Closing Notification
Receive completed closing notifications through a webhook.
Retrieve customer and closing information.
Validate the incoming data.
2. Customer Verification
Verify customer contact details.
Check survey consent.
Prevent duplicate survey invitations.
3. Survey Distribution
Update the customer's Mailchimp contact.
Send an automated feedback survey.
Track invitation status.
4. Feedback Collection
Provide customers with an accessible survey form.
Collect feedback and survey responses.
Store submissions in PostgreSQL.
5. AI Sentiment Analysis

Use Google Gemini to analyze customer responses and classify them into three categories:

Positive: Customer expresses satisfaction with the closing experience.
Neutral: Customer provides mixed, factual, or neither clearly positive nor negative feedback.
Negative: Customer expresses dissatisfaction or identifies problems requiring attention.
6. Google Review Invitation
Send a neutral Google review invitation to all eligible respondents.
Do not use sentiment as a condition for receiving the invitation.
Track review invitation activity.
7. Internal Alerts
Detect negative feedback and potential customer issues.
Send internal email notifications through Gmail.
Enable the team to follow up personally.
8. Reporting & Monitoring
Track completed closings.
Monitor survey invitations and responses.
Store sentiment classifications.
Track Google review invitations.
Monitor negative feedback and follow-up activities.
🗄️ Database Management

PostgreSQL is used to maintain structured records for the entire feedback process.

Suggested data entities include:

Entity	Description
Customers	Customer contact information and consent
Closings	Property closing records
Survey Invitations	Survey email and invitation status
Survey Responses	Submitted customer feedback
Sentiment Analysis	Gemini sentiment results
Review Invitations	Google review invitation records
Follow-ups	Internal alerts and follow-up activity
⚠️ Technical Limitations & Risks
AI Misinterpretation

Google Gemini may misunderstand sarcasm, ambiguous language, or complex customer feedback.

Mitigation: Use human review for uncertain classifications and validate AI-generated results before taking action.

API Availability

SoftPro or Mailchimp APIs may become temporarily unavailable.

Mitigation: Implement retry mechanisms, error handling, execution logs, and failure notifications.

Customer Privacy

Customer information and feedback contain sensitive business data.

Mitigation: Use secure API connections, environment variables, restricted database access, and appropriate data retention policies.

Email Delivery Failures

Survey invitations and internal notifications may fail because of email delivery issues.

Mitigation: Monitor delivery status, configure retries where appropriate, and log failed email operations.

Duplicate Submissions

Customers may submit a survey more than once or trigger repeated webhook events.

Mitigation: Use unique closing identifiers, database constraints, and idempotent workflow logic.

🔐 Security Considerations
Store API keys and credentials securely.
Never commit passwords, API tokens, or database credentials to GitHub.
Use environment variables for sensitive configuration.
Restrict PostgreSQL access to authorized services.
Validate webhook requests before processing.
Apply appropriate customer data retention and privacy policies.
Follow applicable email consent and communication requirements.
⚙️ Setup & Configuration
Prerequisites

Before setting up the automation, ensure you have:

An n8n instance (cloud or self-hosted).
Access to the SoftPro API and webhook configuration.
A Mailchimp account with API access.
A Google Gemini API key.
A PostgreSQL database.
Gmail access for internal notifications.
Configuration Steps
Set up your n8n instance.
Configure the SoftPro webhook to send completed closing notifications.
Connect the SoftPro API credentials.
Configure the Mailchimp API integration.
Set up the n8n feedback form.
Configure PostgreSQL and create the required database tables.
Add Google Gemini credentials for sentiment analysis.
Configure Gmail for internal notifications.
Connect the workflow nodes and configure error handling.
Test the complete workflow using sample closing records and survey submissions.
Note: Actual API endpoints, database schemas, credentials, and workflow configurations depend on the implementation environment.
🎥 Project Demonstration

Watch the workflow demonstrations:

Loom Demo 1 – Automated Client Survey System
Loom Demo 2 – Feedback & Google Review Automation
📈 Expected Benefits
Reduces manual customer feedback collection.
Improves post-closing customer engagement.
Provides AI-powered insights into customer experiences.
Helps identify dissatisfied customers quickly.
Creates a consistent Google review invitation process.
Improves internal team responsiveness.
Provides structured feedback data for reporting and analysis.
🔮 Future Enhancements
Interactive customer feedback dashboards.
Advanced AI-based issue categorization.
Automated assignment of negative feedback to team members.
Survey response analytics and performance reports.
Integration with additional CRM platforms.
Automated follow-up reminders.
Enhanced email delivery and workflow monitoring.
📌 Project Objective

The primary objective of this project is to create a reliable, intelligent, and scalable post-closing feedback automation system that helps businesses understand customer experiences, identify potential problems, improve service quality, and encourage customers to share their experiences through Google reviews.

Project: Scenario 2 – Automated Client Survey and Google Review System

Core Platform: n8n

AI Integration: Google Gemini

Database: PostgreSQL
