# Department of Data Science Website

A single-page application website for the Department of Data Science with a functional contact form.

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Gmail for Email Sending

Since Gmail requires an App Password for third-party applications, you need to:

1. Go to your Google Account settings
2. Enable 2-Step Verification (if not already enabled)
3. Go to App Passwords: https://myaccount.google.com/apppasswords
4. Generate a new App Password for "Mail"
5. Copy the generated 16-character password

### 3. Create Environment File

Create a `.env` file in the root directory:

```env
EMAIL_USER=kaizxark@gmail.com
EMAIL_PASS=your-16-character-app-password
PORT=3000
```

**Important:** Replace `your-16-character-app-password` with the actual App Password you generated.

### 4. Run the Server

```bash
npm start
```

The server will start on `http://localhost:3000`

## Features

- Single-page application with multiple sections
- Functional contact form with email notifications
- Responsive design
- Modern UI with Tailwind CSS

## Contact Form

The contact form sends emails to: **aizxark@gmail.com**

All form submissions include:
- Sender's name
- Sender's email
- Message content
- Reply-to is set to the sender's email for easy replies

