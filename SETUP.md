# Quick Setup Guide

## Step 1: Install Dependencies
```bash
npm install
```

## Step 2: Get Gmail App Password

1. Go to: https://myaccount.google.com/apppasswords
2. Sign in with your Gmail account (aizxark@gmail.com)
3. If 2-Step Verification is not enabled, enable it first
4. Select "Mail" and "Other (Custom name)" 
5. Enter "DS Website" as the name
6. Click "Generate"
7. Copy the 16-character password (it will look like: xxxx xxxx xxxx xxxx)

## Step 3: Create .env File

Create a file named `.env` in this directory with the following content:

```
EMAIL_USER=aizxark@gmail.com
EMAIL_PASS=xxxx xxxx xxxx xxxx
PORT=3000
```

Replace `xxxx xxxx xxxx xxxx` with your actual App Password (you can include or remove spaces, both work).

## Step 4: Run the Server

```bash
npm start
```

Open your browser and go to: http://localhost:3000

## Testing the Contact Form

1. Navigate to the Contact section
2. Fill out the form with your name, email, and message
3. Click "Send Message"
4. Check your Gmail inbox (aizxark@gmail.com) for the email

## Troubleshooting

- **"Invalid login" error**: Make sure you're using an App Password, not your regular Gmail password
- **"Connection timeout"**: Check your internet connection
- **Form not submitting**: Make sure the server is running on port 3000


