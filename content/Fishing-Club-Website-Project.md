# Fishing Club Website Project

## 📋 Overview
A comprehensive fishing club website with calendar, bookable events, venue maps, and external spreadsheet integration.

**Status:** Design Complete - Awaiting Implementation  
**Created:** 2026-04-07  
**Tech Stack:** React, Tailwind CSS, Google Maps API, PapaParse (CSV parsing)

---

## 🎯 Features

### 1. Navigation & Layout
- Glassmorphism design with gradient backgrounds
- Responsive navigation bar
- Four main sections: Home, Calendar, Events, Venues
- Mobile-friendly interface

### 2. Interactive Calendar
- Monthly view with date navigation
- Event indicators (green dots on event days)
- Today's date highlighted
- Events list for selected month
- Quick book functionality

### 3. Bookable Events System
- Event cards with complete details
- Real-time availability tracking
- Progress bars showing booking status
- Color-coded alerts (green/yellow/red based on capacity)
- Booking modal with form (Name, Email, Phone)
- Price display
- Fully booked indicator

### 4. Venues with Google Maps
- Embedded Google Maps for each venue
- Venue cards with:
  - Interactive map preview
  - Full address
  - Description
  - Facilities list (Parking, Toilets, Cafe, etc.)
  - Upcoming events at venue
- Detailed venue modal:
  - Larger map view
  - Complete facility information
  - All events at that location
  - "Get Directions" button (opens Google Maps)

### 5. External Spreadsheet Integration
- Google Sheets integration via CSV export
- Real-time data loading with PapaParse
- Fallback to sample data if sheets not configured
- Two spreadsheets:
  - **Events Sheet**
  - **Venues Sheet**

---

## 🔧 Configuration Required

### Google Sheets Setup

#### Events Spreadsheet Columns
```
title | date | time | venueId | description | maxParticipants | currentBookings | price
```

**Example row:**
```
Spring Bass Tournament | 2026-03-15 | 06:00 | 1 | Annual spring bass fishing competition | 50 | 23 | £45
```

#### Venues Spreadsheet Columns
```
name | address | lat | lng | description | facilities
```

**Example row:**
```
Riverside Lake | Lake Road, Yorkshire, YO1 2AB | 53.9591 | -1.0815 | Beautiful 15-acre lake | Parking,Toilets,Cafe,Tackle Shop
```

### API Keys & URLs to Replace

1. **Google Sheets CSV URLs**
   ```javascript
   const EVENTS_SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/YOUR_EVENTS_SHEET_ID/pub?output=csv';
   const VENUES_SHEET_URL = 'https://docs.google.com/spreadsheets/d/e/YOUR_VENUES_SHEET_ID/pub?output=csv';
   ```

2. **Google Maps API Key**
   ```javascript
   const GOOGLE_MAPS_API_KEY = 'YOUR_GOOGLE_MAPS_API_KEY';
   ```

### How to Publish Google Sheets as CSV

1. Open your Google Sheet
2. Go to **File > Share > Publish to web**
3. Select the specific sheet
4. Choose **CSV** format (NOT web page)
5. Click **Publish**
6. Copy the generated URL
7. Replace in the website code

### How to Get Google Maps API Key

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable **Maps Embed API** and **Maps JavaScript API**
4. Go to **Credentials** and create API key
5. Restrict the key to your domain (optional but recommended)
6. Copy the API key

---

## 📊 Sample Data Included

The website includes sample data for testing:

### Sample Events
- Spring Bass Tournament (March 15, 2026)
- Beginner Fly Fishing Workshop (February 22, 2026)
- Night Carp Session (February 28, 2026)
- Family Fishing Day (March 8, 2026)

### Sample Venues
- Riverside Lake (York area)
- Millstream Fishery (Leeds area)
- Oakwood Reservoir (Bradford area)

---

## 🎨 Design Elements

### Color Scheme
- **Primary:** Emerald Green (#10b981)
- **Secondary:** Blue (#3b82f6)
- **Background:** Dark gradient (Navy to Teal)
- **Accent:** Yellow for warnings/alerts

### Typography
- **Font:** Outfit (Google Fonts)
- **Weights:** 300 (Light), 400 (Regular), 600 (Semibold), 700 (Bold)

### Visual Effects
- Glassmorphism cards
- Hover animations (card lift effect)
- Gradient text headings
- Progress bars for booking capacity
- Event indicator dots on calendar

---

## 💻 Technical Details

### Libraries & Dependencies
```html
<!-- React -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>

<!-- Babel for JSX -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.5/babel.min.js"></script>

<!-- CSV Parsing -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>

<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Font Awesome Icons -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
```

### React Components
- `FishingClubWebsite` - Main app container
- `Navigation` - Top navigation bar
- `HomePage` - Landing page with featured events
- `CalendarView` - Interactive calendar
- `EventsView` - All events grid
- `VenuesView` - Venues with maps
- `BookingModal` - Event booking form
- `VenueModal` - Detailed venue information

### State Management
```javascript
- currentView (home/calendar/events/venues)
- currentMonth (calendar navigation)
- events (array from spreadsheet)
- venues (array from spreadsheet)
- selectedEvent (for booking modal)
- selectedVenue (for venue modal)
- bookingForm (form data)
- loading (data loading state)
```

---

## 🚀 Deployment Options

### Option 1: Static Hosting
- **Netlify** - Drag and drop HTML file
- **Vercel** - Import from GitHub
- **GitHub Pages** - Push to repository
- **Cloudflare Pages** - Connect to Git

### Option 2: WordPress
- Upload as custom page template
- Use in Custom HTML block
- Embed in page builder

### Option 3: Self-Hosted
- Upload to web server via FTP
- Ensure HTTPS for Google Maps API
- Configure CORS if needed

---

## 📝 Next Steps

### Immediate Tasks
- [ ] Create Google Sheets for events and venues
- [ ] Populate sheets with real data
- [ ] Publish sheets as CSV
- [ ] Obtain Google Maps API key
- [ ] Replace placeholder URLs in code
- [ ] Test with real data
- [ ] Deploy to hosting platform

### Future Enhancements
- [ ] User authentication system
- [ ] Payment integration (Stripe/PayPal)
- [ ] Email confirmation system
- [ ] Admin panel for managing bookings
- [ ] Weather forecast integration
- [ ] Member login area
- [ ] Photo gallery
- [ ] News/blog section
- [ ] Social media integration
- [ ] Mobile app version

---

## 🔗 Related Resources

- Google Sheets API Documentation
- [[Google Maps Platform Documentation]]
- React Documentation
- Tailwind CSS Documentation

---

## 📌 Notes

- The booking form currently shows an alert - you'll need to integrate with a backend or form service (e.g., Formspree, EmailJS, or custom API)
- Google Maps API has usage limits on free tier - monitor usage
- Consider caching CSV data to reduce API calls
- Sample coordinates are for Yorkshire area - update for your actual locations
- All times are in 24-hour format
- Dates should be in YYYY-MM-DD format in spreadsheets

---

## 🐛 Troubleshooting

**Maps not showing:**
- Check API key is correct
- Verify Maps Embed API is enabled
- Check browser console for errors
- Ensure coordinates are correct (lat, lng)

**Events not loading:**
- Verify CSV URLs are published (not shared)
- Check sheet column names match exactly
- Look for CORS errors in console
- Ensure sheets are publicly accessible

**Booking form not working:**
- Currently shows alert only
- Needs backend integration for real bookings
- Consider: EmailJS, Formspree, or custom API

---

**Tags:** #webdev #fishing #react #project #google-sheets #maps