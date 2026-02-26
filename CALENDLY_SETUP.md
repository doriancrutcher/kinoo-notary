# Calendly Integration Setup Guide

## Quick Setup Steps

### 1. Create Calendly Account
- Go to [calendly.com](https://calendly.com)
- Sign up for a free account (or paid if you need advanced features)
- Complete your profile

### 2. Create Your Notary Event Type
- Click "Event Types" → "New Event Type"
- Name it: "Remote Notary Appointment" or "Notary Service"
- Set duration: 15-30 minutes (or create multiple types for different durations)
- Add description: "Remote online notarization via secure video call"
- Set availability (your working hours)
- Add questions:
  - "What type of document needs notarization?" (dropdown: Real Estate, POA, Affidavit, Loan Document, Other)
  - "How many documents?" (number)
  - "Any special requirements?" (text, optional)

### 3. Get Your Calendly Link
- Go to your event type
- Copy the "Share Link" or "Embed" code
- Your link will look like: `https://calendly.com/your-username/notary-appointment`

### 4. Update the Website

#### Option A: Inline Widget (Recommended - Already Set Up)
1. Open `index.html`
2. Find the booking section (around line 280)
3. Replace `your-username` in this line:
   ```html
   data-url="https://calendly.com/your-username/notary-appointment"
   ```
4. Replace with your actual Calendly link

#### Option B: Popup Widget (Alternative)
If you prefer a popup instead of inline, replace the booking section with:
```html
<!-- Calendly link widget begin -->
<link href="https://assets.calendly.com/assets/external/widget.css" rel="stylesheet">
<script src="https://assets.calendly.com/assets/external/widget.js" type="text/javascript" async></script>
<a href="" onclick="Calendly.initPopupWidget({url: 'https://calendly.com/your-username/notary-appointment'});return false;">Book Appointment</a>
<!-- Calendly link widget end -->
```

### 5. Customize Calendly (Optional)
- Add your logo
- Match colors to your website
- Set up email reminders
- Add payment integration (Stripe) if needed
- Set buffer time between appointments

## Reducing Onboarding Steps

### Current Setup (Minimal Steps):
1. ✅ Click "Book Appointment"
2. ✅ Select date/time
3. ✅ Enter name & email
4. ✅ Answer quick questions (document type, count)
5. ✅ Confirm booking
6. ✅ Receive confirmation email with video link

### To Make It Even Simpler:
- **Remove unnecessary questions** - Only ask what's essential
- **Pre-fill what you can** - Use URL parameters if possible
- **Clear instructions** - Add helpful text in Calendly description
- **One-click booking** - Use popup widget for instant access

## Payment Integration (Optional)

If you want to collect payment through Calendly:
1. Upgrade to Calendly Premium ($10/month)
2. Connect Stripe account
3. Set pricing in event type settings
4. Payment collected automatically when booking

## Email Automation

Calendly automatically sends:
- ✅ Confirmation email (immediately)
- ✅ Reminder email (24 hours before)
- ✅ Follow-up email (after appointment)

You can customize these in Calendly settings.

## Tips for Best User Experience

1. **Clear Availability** - Set realistic availability, update regularly
2. **Buffer Time** - Add 15 min buffer between appointments
3. **Timezone** - Calendly auto-detects, but you can set default
4. **Multiple Event Types** - Create different types for:
   - Single document (15 min)
   - Multiple documents (30 min)
   - Rush service (if offered)
5. **Cancellation Policy** - Set clear cancellation rules

## Testing

Before going live:
1. Book a test appointment yourself
2. Check email confirmations
3. Verify calendar sync (if using Google Calendar)
4. Test on mobile device
5. Test cancellation flow

## Support

- Calendly Help: [help.calendly.com](https://help.calendly.com)
- Calendly Community: [community.calendly.com](https://community.calendly.com)

---

**Next Step**: Replace `your-username` in `index.html` with your actual Calendly username/event slug!
