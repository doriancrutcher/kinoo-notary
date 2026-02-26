# Quick Calendly Setup - 3 Steps

## ✅ Step 1: Get Your Calendly Link

1. Go to [calendly.com](https://calendly.com) and sign up (free)
2. Create an event type: "Remote Notary Appointment"
3. Copy your event link - it looks like:
   ```
   https://calendly.com/your-username/notary-appointment
   ```

## ✅ Step 2: Update index.html

1. Open `index.html`
2. Find line 275 (in the booking section)
3. Replace `YOUR-USERNAME` and `EVENT-SLUG` with your actual Calendly details

**Example:**
If your Calendly link is: `https://calendly.com/debbie-kinoo/notary`

Change this:
```html
data-url="https://calendly.com/YOUR-USERNAME/EVENT-SLUG"
```

To this:
```html
data-url="https://calendly.com/debbie-kinoo/notary"
```

## ✅ Step 3: Test It!

1. Open `index.html` in your browser
2. Scroll to the "Book Your Appointment" section
3. You should see your Calendly calendar embedded
4. Try booking a test appointment

---

## That's It! 🎉

Your Calendly is now integrated. The calendar will appear inline on the booking page.

## Optional: Customize Your Calendly

- **Add your logo** in Calendly settings
- **Match colors** to your website theme
- **Set up email reminders** (automatic)
- **Add payment** if you want to collect fees upfront (requires Premium)

## Need Help?

- Calendly Support: [help.calendly.com](https://help.calendly.com)
- The widget script is already included - just update the URL!
