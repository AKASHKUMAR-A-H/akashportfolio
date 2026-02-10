# EmailJS Setup Instructions

To make your contact form send actual emails to `akashkumarah494@gmail.com`, you need to set up EmailJS. Follow these steps:

## Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

## Step 2: Create Email Service

1. After logging in, go to **Email Services** in the dashboard
2. Click **Add New Service**
3. Choose your email provider (Gmail is recommended)
4. Connect your Gmail account and grant permissions
5. Note down your **Service ID** (it will look like `service_xxxxxxx`)

## Step 3: Create Email Template

1. Go to **Email Templates** in the dashboard
2. Click **Create New Template**
3. Use the following template:

```
Subject: New Contact Form Message from {{from_name}}

From: {{from_email}}

Message:
{{message}}

---
This message was sent from your personal website contact form.
```

4. Save the template and note down your **Template ID** (it will look like `template_xxxxxxx`)

## Step 4: Get Your Public Key

1. Go to **Account** → **API Keys**
2. Copy your **Public Key**

## Step 5: Update Your JavaScript

Open `script.js` and replace the placeholder values:

```javascript
// Replace this line:
emailjs.init("YOUR_PUBLIC_KEY");

// With your actual public key:
emailjs.init("your_actual_public_key_here");

// Replace this line:
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)

// With your actual IDs:
emailjs.send('service_your_service_id', 'template_your_template_id', templateParams)
```

## Step 6: Test Your Contact Form

1. Open your website in a browser
2. Fill out the contact form with test data
3. Click "Send Message"
4. Check your email inbox for the message

## Important Notes

- EmailJS free plan allows 200 emails per month
- Emails will be sent from your connected Gmail account
- Make sure to keep your API keys secure
- Test thoroughly before deploying to production

## Troubleshooting

If emails don't send:
1. Check browser console for error messages
2. Verify all IDs are correctly copied
3. Ensure your Gmail connection is active
4. Check if you've exceeded the free plan limit

For more help, visit [EmailJS Documentation](https://www.emailjs.com/docs/)
