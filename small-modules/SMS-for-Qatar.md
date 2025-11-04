# SMS for Qatar API Server

A Node.js server that provides a RESTful API interface for sending SMS messages using a SOAP-based SMS service.

## Features

- RESTful API endpoint for sending SMS messages
- SOAP client integration
- Environment variable configuration
- Error handling and logging
- Support for international phone numbers with extensions

## Prerequisites

- Node.js installed
- npm package manager
- Access to the SMS SOAP service
- Valid ApplicationID and Password for the SMS service

## Installation

1. Clone or download the module
2. Install dependencies:
```bash
npm install
```

## Configuration

Create a `.env` file with the following variables:
```env
PORT=3000
WSDL_URL=your_wsdl_url
APPLICATION_ID=your_application_id
PASSWORD=your_password
```

## API Usage

### Send SMS

**Endpoint:** `POST /sms-push`

**Request Body:**
```json
{
  "mobileNumber": "123456789",
  "messageText": "Your message here",
  "extension": "962"  // Optional, defaults to "962"
}
```

**Response:**
- Success: SOAP service response
- Error: Error message with appropriate HTTP status code

## Security Features

- Uses helmet for enhanced security
- CORS support
- Environment variable based configuration
- Error handling and logging with winston

## Running the Server

```bash
node server.js
```

The server will start on the configured port (default: 3000).