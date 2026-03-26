# RoadFix

## Current State
Existing app has:
- LandingPage with demo login buttons (user/captain/admin)
- UserDashboard with request help flow and fake map
- CaptainDashboard with online/offline toggle, accept/reject
- CaptainRegistration with 3-step form
- AdminPanel with captain approve/reject, bookings, users tabs
- Yellow/black Rapido-style color scheme
- English/Tamil language toggle
- Empty Motoko backend (no real persistence)

## Requested Changes (Diff)

### Add
- **User Login Flow** (7-step onboarding):
  1. Phone number input + "Send OTP" button
  2. 6-digit OTP verification screen with resend timer
  3. Profile setup: Full Name + Gender selection
  4. Notification preference: SMS or WhatsApp
  5. Location permission screen with map preview (OpenStreetMap/Leaflet)
  6. Success screen redirecting to home
- **Full interactive map** on UserDashboard using Leaflet (OpenStreetMap) showing user location, nearby captain markers
- **Full interactive map** on CaptainDashboard showing user request location and route
- **Live booking flow simulation**: Searching → Captain Assigned → On the Way → Completed states
- **Captain incoming request popup** with user location on map, Accept/Reject buttons
- **Booking status tracking** on user side: captain name, ETA, moving marker simulation
- **SOS emergency button** on user dashboard
- **In-app chat** mock UI after booking accepted
- **Payment screen** (cash/online selection) after service completed
- **Rating screen** after payment
- **Booking history** tab in user dashboard
- **Captain earnings dashboard** with daily/weekly stats
- **Captain document upload UI** in registration (profile photo, license, ID proof, selfie)
- **Admin document review** - view uploaded docs, selfie vs ID comparison, approve/reject with reason
- **Dark/light mode toggle** in header
- **Push notification banners** (simulated)

### Modify
- Replace placeholder map div with real Leaflet map integration (no Google Maps API key needed)
- Enhance CaptainRegistration to include file upload steps for all 5 documents
- Enhance AdminPanel captain cards to show document thumbnails and verification status
- Improve overall mobile-first layout and animations
- Improve booking flow animations and state transitions

### Remove
- Fake map placeholder divs
- Hardcoded orange colors (replace with consistent yellow #FACC15 + black)

## Implementation Plan
1. Install react-leaflet and leaflet for map integration
2. Build 7-step UserOnboarding component replacing LandingPage login
3. Update UserDashboard with Leaflet map, nearby captains, booking flow states, SOS button, chat, payment, rating screens
4. Update CaptainDashboard with Leaflet map, incoming request popup with accept/reject, status update buttons, earnings tab
5. Update CaptainRegistration with file upload fields for all document types
6. Update AdminPanel with document review UI
7. Add dark mode context and toggle
8. Add simulated real-time booking state machine
9. Add booking history and earnings data
