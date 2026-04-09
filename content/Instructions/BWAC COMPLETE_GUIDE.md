# Big Waters Angling Club - Complete Management System
## With Interactive Google Maps Integration

## 📋 System Overview

Your complete club management solution with Excel-powered data and embedded Google Maps for all venues.

## 📦 Complete Package Includes

1. **big-waters-complete.html** - Full website with venues, events, membership, and maps
2. **venues_database.xlsx** - Venues with GPS coordinates and facilities
3. **events_database.xlsx** - Events calendar and booking tracking
4. **membership_database.xlsx** - Membership tiers and member records

## 🗺️ NEW: Venues & Maps System

### Venues Database Features

The venues spreadsheet includes:
- **8 Pre-loaded Venues**: Lakes, rivers, clubhouse, and training facilities
- **Google Maps Integration**: Each venue displays an embedded map
- **GPS Coordinates**: Precise latitude/longitude for accurate mapping
- **Detailed Information**: Facilities, capacity, fish species, access details
- **Interactive Cards**: Click to view full details and larger maps

### How Venues Work

1. **Automatic Map Embedding**
   - Each venue card shows an embedded Google Map
   - Maps are generated from GPS coordinates in spreadsheet
   - No manual map configuration needed

2. **Venue Information Displayed**
   - Name, type, and description
   - Full address with postcode
   - Fish species available
   - Opening hours
   - Parking availability
   - Disabled access information
   - Contact details
   - Facilities list (toilets, cafe, tackle shop, etc.)

3. **Interactive Features**
   - Click venue card for detailed modal view
   - Larger map in modal popup
   - "Open in Google Maps" button for navigation
   - Venues linked from events (click location to see venue)

## 📍 Managing Venue Data

### Finding GPS Coordinates

**Method 1: Google Maps Desktop**
1. Go to https://maps.google.com
2. Search for or navigate to your venue location
3. Right-click on the exact spot
4. Click the coordinates (e.g., "53.8321, -1.2543")
5. Coordinates are copied to clipboard
6. Paste into Excel (Latitude column, then Longitude column)

**Method 2: Google Maps Mobile**
1. Open Google Maps app
2. Long-press on venue location
3. Tap the coordinates at top of screen
4. Copy and paste into spreadsheet

**Method 3: Google Maps Share**
1. Find location on Google Maps
2. Click "Share"
3. Copy the link
4. Extract coordinates from URL (numbers between @ and ,15z)

### Editing Venues Spreadsheet

**Columns Explained:**

| Column | Description | Example |
|--------|-------------|---------|
| Venue ID | Unique number | 1, 2, 3... |
| Venue Name | Display name | "North Lake" |
| Type | Category | Lake, River, Facility, Training |
| Description | Full details | "15-acre lake with island features..." |
| Address | Street address | "Waterside Lane, Countryside" |
| Postcode | UK postcode | "LS25 3AB" |
| Latitude | GPS coordinate | 53.8321 |
| Longitude | GPS coordinate | -1.2543 |
| Facilities | Comma-separated | "Toilets, Parking, Cafe" |
| Capacity | Max anglers | 40 |
| Parking | Details | "Yes - 50 spaces" |
| Disabled Access | Yes/No/Limited | "Yes" |
| Contact | Phone number | "01234 567890" |
| Opening Hours | Schedule | "Dawn to Dusk" |
| Fish Species | Available species | "Carp, Pike, Roach" |
| Status | Active/Closed | "Active" |

### Adding a New Venue

1. Open `venues_database.xlsx`
2. Go to "Venues Database" sheet
3. Add new row at bottom
4. Fill in all columns:
   - Give unique Venue ID (next number in sequence)
   - Enter venue name and details
   - **IMPORTANT**: Get GPS coordinates from Google Maps
   - Add facilities separated by commas
   - Set status to "Active"
5. Save file
6. Upload to website
7. New venue appears automatically with map!

### Example: Adding "Secret Carp Pool"

```
Venue ID: 9
Venue Name: Secret Carp Pool
Type: Lake
Description: Hidden 3-acre pool with specimen carp up to 40lbs
Address: Hidden Valley Lane, Countryside
Postcode: LS25 3AJ
Latitude: 53.8356
Longitude: -1.2478
Facilities: Parking, Night Fishing
Capacity: 10
Parking: Yes - 12 spaces
Disabled Access: Limited
Contact: 01234 567890
Opening Hours: Members Only - 24hr
Fish Species: Carp, Tench
Status: Active
```

## 🔗 Linking Events to Venues

### Automatic Venue Links

Events automatically link to venues when:
1. Event "Location" matches a "Venue Name" exactly
2. System finds the venue and creates clickable link
3. Clicking the venue name opens venue details modal

**Example:**
- Event Location: "North Lake"
- Venue Name: "North Lake"
- ✓ Automatic link created!

**Tips:**
- Use exact same names in both spreadsheets
- Copy/paste venue names to avoid typos
- Match capitalization exactly

### Displaying Venue on Event

When linked, events show:
- Clickable venue name with map icon (📍)
- Click opens venue modal with:
  - Full venue details
  - Large interactive map
  - Facilities information
  - "Open in Google Maps" for directions

## 🗓️ Complete Workflow

### Initial Setup

1. **Load Venues First**
   - Upload `venues_database.xlsx`
   - Verify all maps display correctly
   - Check coordinates are accurate

2. **Load Events**
   - Upload `events_database.xlsx`
   - Verify venue links work
   - Test location clicks

3. **Load Membership**
   - Upload `membership_database.xlsx`
   - Verify all plans display

### Regular Updates

**Weekly:**
- Update event bookings
- Add new events if needed
- Check venue availability

**Monthly:**
- Review venue information
- Update fish species if stocking changed
- Verify opening hours are current
- Update facilities if added/removed

**Seasonal:**
- Update venue descriptions
- Modify opening hours for summer/winter
- Close venues for maintenance
- Add new venues as acquired

## 🎯 Using the System

### For Club Administrators

1. **Managing Venues**
   - Edit spreadsheet to update details
   - Upload to see changes instantly
   - Coordinates update maps automatically

2. **Managing Events**
   - Link events to venues using exact names
   - Track bookings in real-time
   - Download booking reports

3. **Managing Memberships**
   - Update prices and benefits
   - Track member counts
   - Adjust capacity limits

### For Club Members

1. **Finding Venues**
   - Browse all venues with maps
   - See facilities and fish species
   - Get directions via Google Maps
   - Check opening hours and access

2. **Booking Events**
   - View upcoming events
   - Click venue to see location
   - Book with secure form
   - Receive confirmation reference

3. **Choosing Membership**
   - Compare all tiers
   - See benefits clearly
   - Select right plan
   - Apply online

## 🔧 Advanced Features

### Google Maps API

The system uses Google Maps Embed API with:
- Embedded maps on each venue card
- Larger maps in detail modals
- Direct links to Google Maps for navigation
- Automatic pin placement using coordinates

### Responsive Design

- Maps resize for mobile devices
- Venue cards stack on small screens
- Touch-friendly for tablets
- Desktop optimized for large displays

### Data Validation

Before uploading, check:
- ✓ Venue IDs are unique
- ✓ Coordinates are in decimal format (not degrees/minutes)
- ✓ Latitude between 49-61 (UK range)
- ✓ Longitude between -8 and 2 (UK range)
- ✓ Event locations match venue names exactly
- ✓ All required fields filled in

## 📊 Sample Data Included

### Venues (8 pre-loaded)
1. North Lake - Premier carp fishing
2. South Lake - Family fishing
3. East Lake - Night fishing specialist
4. West Lake - Youth fishing area
5. River Section Alpha - Barbel fishing
6. River Section Beta - Fly fishing
7. Clubhouse & Grounds - Events venue
8. Practice Casting Pool - Training area

### Events (8 pre-loaded)
- Spring Pike Challenge
- Beginner's Workshop
- Social Evening & AGM
- Night Fishing Session
- Youth Angling Day
- Advanced Fly Fishing
- Summer Cup Competition
- Family Fun Day

### Membership (5 tiers)
- Junior (Under 16)
- Full Member (Most popular)
- Senior (65+)
- Day Ticket (Visitors)
- Family (Best value)

## 🚨 Troubleshooting

### Maps Not Displaying?

**Problem**: Venue cards show blank maps
**Solution**: 
- Check latitude/longitude are numbers (not text)
- Verify coordinates are in correct columns
- Ensure no special characters in coordinates
- Try different venue - if others work, coordinate issue

### Venue Links Not Working?

**Problem**: Event location doesn't link to venue
**Solution**:
- Check spelling matches exactly
- Verify venue name in both spreadsheets
- Ensure venue Status is "Active"
- Case-sensitive - "North Lake" ≠ "north lake"

### Coordinates Wrong Location?

**Problem**: Map shows wrong place
**Solution**:
- Double-check coordinates copied correctly
- Verify latitude and longitude not swapped
- Latitude should be ~49-61 for UK
- Longitude should be ~-8 to 2 for UK
- Get fresh coordinates from Google Maps

## 💡 Best Practices

### Venue Management

1. **Accurate Coordinates**
   - Use exact pin location, not approximate
   - Zoom in close on Google Maps before copying
   - Test by clicking "Open in Google Maps" button

2. **Descriptive Information**
   - Write engaging descriptions
   - Highlight unique features
   - Mention recent improvements
   - Update seasonally

3. **Facilities List**
   - Keep current (add new, remove unavailable)
   - Use consistent naming
   - Separate with commas only
   - Common items: Toilets, Parking, Cafe, Tackle Shop, Disabled Platforms

### Event Planning

1. **Link to Venues**
   - Always use exact venue names
   - Consider which venue suits event type
   - Check venue capacity vs event size
   - Verify venue available on date

2. **Capacity Planning**
   - Don't exceed venue capacity
   - Consider parking limits
   - Account for disabled access needs
   - Plan for weather (indoor alternatives)

## 📞 Support

Questions? Contact:
- **Email**: info@bigwatersangling.co.uk
- **Phone**: 01234 567890
- **Hours**: Mon-Fri 9am-5pm

## 🎓 Training Resources

### Video Tutorials (Future)
- How to add GPS coordinates
- Editing venue information
- Linking events to venues
- Using the admin panel

### Documentation
- This guide (you're reading it!)
- Excel column reference
- Venue types explained
- Google Maps coordinate guide

## 🚀 Next Steps

1. ✅ Load all three databases
2. ✅ Verify maps display correctly
3. ✅ Test venue links from events
4. ✅ Check mobile responsiveness
5. ✅ Customize with your branding
6. ✅ Update venue descriptions
7. ✅ Add your real coordinates
8. ✅ Test booking process
9. ✅ Share with members!

---

**Big Waters Angling Club Management System v2.0**
*Now with Interactive Google Maps*

© 2026 Big Waters Angling Club
