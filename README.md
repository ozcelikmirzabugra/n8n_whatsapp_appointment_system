# Star Berber Appointment System

A comprehensive WhatsApp-based appointment management system for Star Berber using n8n automation and AI agent technology.

## Overview

This system enables customers to book, update, and cancel appointments through WhatsApp using an intelligent AI agent. The system integrates with Google Sheets for data storage and Google Calendar for appointment scheduling.

## System Architecture

### Components

1. **WhatsApp Integration** - Handles incoming messages via Evolution API
2. **AI Agent** - Powered by Google Gemini 2.5 Flash for natural language processing
3. **Google Sheets** - Stores customer appointment data
4. **Google Calendar** - Manages actual appointment scheduling
5. **Memory System** - Maintains conversation context

## Features

### Appointment Management
- **Create Appointments** - Book new appointments with customer details
- **Update Appointments** - Modify existing appointment details
- **Cancel Appointments** - Cancel appointments with confirmation
- **Appointment Queries** - Check appointment status using unique codes

### Smart Features
- **Natural Language Processing** - Understands English language input
- **Automatic Date/Time Conversion** - Converts relative dates ("tomorrow", "Tuesday") to actual dates
- **Business Hours Validation** - Ensures appointments are within operating hours
- **Conflict Detection** - Prevents double-booking
- **Conversation Memory** - Maintains context across interactions

## Services & Pricing

* Hair wash ($15)
* Hair cut ($75)
* Beard trim ($60)
* Hair + beard cut ($110)

## Business Rules

### Operating Hours
- **Days**: Monday to Saturday (Closed on Sundays)
- **Hours**: 09:00 - 23:00
- **Duration**: Each service takes 1 hour

### Appointment Rules
- No appointments for past dates/times
- No appointments outside business hours
- No appointments on Sundays
- Automatic time conversion (e.g., "1" = "13:00")
- Unique 10-character appointment codes for customer reference

## File Structure

### `n8n_appointment_AI_agent_flow.json`
This is the main n8n workflow file that contains:

#### Nodes
- **WhatsApp Trigger** - Receives incoming WhatsApp messages
- **AI Agent** - Processes messages using the AI prompt
- **Google Sheets Tools**:
  - `customer_appointment_add` - Adds new appointments
  - `customer_appointment_update` - Updates existing appointments
  - `customer_appointment_list` - Queries appointment data
- **Google Calendar Tools**:
  - `calendar_add` - Creates calendar events
  - `calendar_update` - Updates calendar events
  - `calendar_delete` - Deletes calendar events
  - `calendar_data` - Queries calendar availability
- **Memory Buffer** - Maintains conversation context
- **Message Sender** - Sends responses back to WhatsApp

#### Workflow Features
- Session-based memory management
- Tool integration for data operations
- Error handling and validation
- Multi-step appointment processes

### `AI_agent_prompt.md`
This contains the comprehensive prompt that defines the AI agent's behavior:

#### Key Sections
- **Role Definition** - Star Berber assistant identity
- **Core Rules** - Fundamental operating principles
- **Appointment Processes** - Step-by-step workflows for create/update/cancel
- **Date/Time Rules** - Time conversion and validation logic
- **Service Information** - Available services and pricing
- **Business Hours** - Operating schedule and restrictions
- **Tool Descriptions** - Available automation tools
- **Response Format** - Standardized output formatting

## Setup Instructions

### Prerequisites
1. n8n instance (self-hosted or cloud)
2. Google Workspace account with:
   - Google Sheets API access
   - Google Calendar API access
3. Evolution API for WhatsApp integration
4. Google AI (Gemini) API access

### Configuration Steps

1. **Import Workflow**
   - Import `n8n_appointment_AI_agent_flow.json` into your n8n instance

2. **Configure Credentials**
   - Set up Google Sheets OAuth2 credentials
   - Set up Google Calendar OAuth2 credentials
   - Set up Evolution API credentials
   - Set up Google AI API credentials

3. **Update Configuration**
   - Replace `your phone number` with your WhatsApp number in the If node
   - Update Google Sheets document ID if needed
   - Configure calendar ID for your business

4. **Activate Workflow**
   - Enable the workflow in n8n
   - Test with a sample message

### Google Sheets Structure

The system expects a Google Sheet with the following columns:
- `Appointment No` - Unique appointment code
- `Name Surname` - Customer name
- `Phone` - Customer phone
- `Service` - Service type
- `Date` - Appointment date
- `Time` - Appointment time
- `Service Status` - Status (waiting/completed/cancelled)
- `Service Price` - Service price
- `eventid` - Google Calendar event ID
- `cancellation date` - Cancellation date (if applicable)

## Usage Examples

### Creating an Appointment
```
Customer: "Can I get an appointment tomorrow at 2?"
AI: "Hello! I can create an appointment for tomorrow at 14:00.
     Which service would you like?"
```

### Updating an Appointment
```
Customer: "I want to update my appointment. Appointment no: ABC1234567"
AI: "I found your appointment. What information would you like to update?"
```

### Canceling an Appointment
```
Customer: "I want to cancel my appointment. Appointment no: ABC1234567"
AI: "I understand you want to cancel your appointment. Do you confirm?"
```

## Technical Details

### AI Model
- **Model**: Google Gemini 2.5 Flash
- **Temperature**: 0.4 (balanced creativity and consistency)
- **Context Window**: 50 messages maintained in memory

### Data Flow
1. WhatsApp message received
2. Message processed by AI agent
3. Required tools called based on intent
4. Google Sheets/Calendar updated
5. Response sent back to customer

### Error Handling
- Invalid appointment codes
- Past date/time requests
- Business hours violations
- Double-booking conflicts
- Missing customer information

## Security & Privacy

- Customer data stored securely in Google Sheets
- No sensitive information shared in responses
- Session-based memory for conversation context
- Unique appointment codes for customer identification

## Maintenance

### Regular Tasks
- Monitor workflow execution logs
- Review appointment data accuracy
- Update service pricing as needed
- Backup Google Sheets data

### Troubleshooting
- Check n8n execution logs for errors
- Verify API credentials are valid
- Ensure Google Sheets permissions are correct
- Test calendar integration regularly

## Support

For technical support or questions about the system:
- Check n8n execution logs
- Verify all API credentials are active
- Ensure Google Workspace permissions are correct
- Test with sample messages to isolate issues

## Version History

- **v1.0** - Initial release with basic appointment management
- Includes create, update, cancel, and query functionality
- Integrated with Google Sheets and Calendar
- WhatsApp integration via Evolution API

---

*This system is designed for Star Berber and provides a complete appointment management solution through WhatsApp automation.*
