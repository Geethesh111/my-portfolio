# Email Setup Guide for Contact Form

Your contact form is ready to send emails to **geetheswar111@gmail.com**. Follow these steps to activate it:

## Option 1: Using EmailJS (Recommended - Free & Easy)

### Step 1: Create an EmailJS Account
1. Visit: https://www.emailjs.com
2. Click "Sign Up" → Create a free account
3. Confirm your email

### Step 2: Get Your Public Key
1. After login, go to **Dashboard**
2. Click **Account** (top right)
3. Copy your **Public Key** from the API Keys section
4. Save it somewhere safe

### Step 3: Connect Gmail Service
1. Go to **Email Services** (left sidebar)
2. Click **Add New Service**
3. Select **Gmail**
4. Click **Connect Account**
5. Sign in with: **geetheswar111@gmail.com**
6. Click **Authorize**
7. Copy the **Service ID** (looks like: `service_xxxxx`)

### Step 4: Create Email Template
1. Go to **Email Templates** (left sidebar)
2. Click **Create New Template**
3. Name it: `contact_form`
4. Use these template variables:
   - Recipient Email: `{{to_email}}`
   - Subject: `New Message from {{from_name}}`
   - Body template (HTML):
   ```
   <p><strong>From:</strong> {{from_name}}</p>
   <p><strong>Email:</strong> {{from_email}}</p>
   <p><strong>Subject:</strong> {{subject}}</p>
   <p><strong>Message:</strong></p>
   <p>{{message}}</p>
   ```
5. Click **Save** and copy the **Template ID** (looks like: `template_xxxxx`)

### Step 5: Update Your HTML File
In **index.html** at **Line 1769**, replace:
```
const PUBLIC_KEY = 'YOUR_PUBLIC_KEY';
```
With your actual public key:
```
const PUBLIC_KEY = 'your_actual_public_key_here';
```

### Step 6: Update Service & Template IDs
Find line that contains:
```
emailjs.send('service_gmail', 'template_contact', templateParams)
```

Replace with your actual IDs:
```
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', templateParams)
```

### Done!
Now when users fill the form, emails will be sent directly to **geetheswar111@gmail.com** ✓

---

## Option 2: Simpler Alternative (Formspree)

If EmailJS seems complicated, use **Formspree** instead:

1. Visit: https://formspree.io
2. Sign up with your Gmail
3. Create a form with endpoint: https://formspree.io/f/YOUR_FORM_ID
4. Replace form action in HTML with this endpoint
5. All emails go to your Gmail inbox automatically

---

## Testing

After setup:
1. Open your portfolio in browser
2. Scroll to **Contact** section
3. Fill the form with test data
4. Click **Send Message**
5. Check your **geetheswar111@gmail.com** inbox

You should receive the message within seconds!
