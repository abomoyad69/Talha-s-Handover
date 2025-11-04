# Node Mailer Module

A simple Node.js email sending module using the `nodemailer` package with Microsoft Office 365 SMTP configuration.

## Features

- Sends emails using Office 365 SMTP server
- Supports both plain text and HTML email content
- Uses secure SMTP connection (Port 587)

## Prerequisites

- Node.js installed
- npm package manager
- Office 365 email account

## Installation

1. Clone or download the module
2. Install dependencies:
```bash
npm install
```

## Configuration

Update the following credentials in `script.js`:
- `user`: Your Office 365 email address
- `pass`: Your email account password or app-specific password

## Usage

The script provides a simple way to send emails:

```javascript
const main = async () => {
  // Configure email options
  let info = await transporter.sendMail({
    from: 'your-email@domain.com',
    to: "recipient@domain.com",
    subject: "Your Subject",
    text: "Plain text content",
    html: "<b>HTML content</b>",
  });
};
```

Run the script:
```bash
node script.js
```

## Security Note

- Never commit sensitive credentials to version control
- Consider using environment variables for email credentials
- Use app-specific passwords when possible