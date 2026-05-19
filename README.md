# SafeRoute_project
This is SafeRoute — a community-powered women's safety navigation platform. Built entirely using MeDo, with no traditional coding whatsoever.

#Youtube Video Link
https://youtu.be/rAbyyWQNStY

## Application Description
A community-powered women's safety web application where users can report unsafe areas, check route safety scores before traveling, access emergency SOS features, browse safety tips, and contribute to a shared safety map. Users register with a username and password to access protected features.

## Target Users
Women and anyone concerned about personal safety who wants to stay informed about unsafe areas in their community and plan safer routes.

# Page Structure and Functionality
### Home Page (/)
Hero Section: Full-width gradient banner (purple-to-blue) with the app shield logo, headline "Every Woman Deserves to Feel Safe", and tagline "Community-powered safety navigation"
Call-to-Action Buttons: "Find Safe Route" (primary) and "Report Danger" (secondary/outline) — both navigate to their respective pages
Statistics Bar: Three stat cards showing:
Total Reports (count from reports table)
Cities Covered (unique cities from reports)
Users Protected (count from profiles table)
How It Works Section: Three-step cards explaining the flow:
Step 1: Report — Report unsafe areas you encounter
Step 2: Check Route — Check route safety scores before traveling
Step 3: Stay Safe — Use SOS features and stay connected
CTA Section: Bottom banner prompting users to sign up
### Login Page (/login)
Username and password login form
Link to signup page for new users
Redirects to home page on successful login
Shows "Welcome back to SafeRoute!" toast on success
### Signup Page (/signup)
Registration form with: Full Name, Username (letters/numbers/underscores only), Password (min 6 chars), Confirm Password
Checkbox for agreeing to User Agreement and Privacy Policy
Link to login page for existing users
Redirects to home page on successful registration
Creates user profile in profiles table via Supabase trigger
### Report Page (/report) — Requires Login
Submit a danger report form with fields:
Location (text input, required)
City (text input, required)
Country (text input, required)
Danger Type (5 selectable cards): Harassment, Poor Lighting, Violence, Theft, Other
Time of Day (5 selectable cards): Morning, Afternoon, Evening, Night, All Times
Description (textarea, required)
Anonymous toggle switch
Submit button full-width on mobile
On success: increments user's safety_score by 10, shows success toast, navigates to /map
### Safe Route Page (/safe-route) — Requires Login
Route safety checker with two input fields:
Starting Point (freeform text)
Destination (freeform text)
Keyword Extraction: Backend parses user input to extract city/location keywords from comma-separated addresses, filtering out noise words like "street", "road", "near", "the", "and", etc.
Queries reports table with Supabase .or() filter matching any extracted keyword against city or location columns
Safety Score Calculation: 100 if no matching reports found; otherwise calculated based on number and recency of matching danger reports
Results Display: Safety score badge (green/yellow/red based on score), list of unsafe areas found along the route with danger type badges
Share button to copy route info
### Community Map / Reports Page (/map) — Requires Login
Browse all community-submitted danger reports
Filters: City dropdown, Danger Type dropdown, Time of Day dropdown
Sort Options: Sort by Most Confirmed (default) or Most Recent
Report Cards: Each card displays:
Danger type badge with emoji icon
Location, City, Country
Description
Time of day badge
Confirmation count with color-coded button (grey=0, yellow=1-2, red=3+)
Confirm button — users can confirm a report once; button disabled after confirming
Reports sorted by confirmation count (most confirmed first)
Card layout switches from grid to stacked on mobile
### SOS Page (/sos) — Requires Login
Emergency SOS Button: Large prominent button that triggers SOS dialog with options to share location and contact emergency services
Emergency Numbers: Expandable list of country emergency numbers (US 911, UK 999, India 112, Pakistan 15/1099, etc.) — each number is a clickable tel: link
Safe Spaces Nearby: Community-added safe locations (Police Station, Hospital, Community Center, Cafe, Store, Other) with name, address, city, country
"Add Space" button opens a form to submit new safe spaces
Trusted Contacts: Manage up to 3 trusted contacts (name, phone, email) — add/delete with validation that phone or email is required
Location Sharing Dialog: Copy current page URL to clipboard for sharing location with contacts
### Safety Tips Page (/safety-tips) — Requires Login
5 accordion sections with emoji icons:
Walking Alone — Stay on well-lit streets, walk confidently, keep phone charged, share route, trust instincts
Public Transport Safety — Sit near driver, stay awake, keep bags zipped, note exits, avoid sharing destination
If You Feel Followed — Enter busy place, call loudly, contact authorities, don't go home, make eye contact
Digital Safety — Don't share live location publicly, strong passwords, careful on social media, save emergency numbers, keep battery above 20%
Self Defense — Carry whistle/keys, vulnerable areas to target, use elbows/knees, make noise, run if possible
2.9 Profile Page (/profile) — Requires Login
Stats Cards: Safety Score, Reports Submitted, Reports Confirmed
Notification Settings: Toggle switches for Email and Push notifications, saved to profiles.notification_preferences
Trusted Contacts: Add up to 3 contacts (name, phone, email) with delete functionality
Report History: List of user's submitted reports with danger type, location, date, and description
# Database Schema
## Tables
### profiles (managed by Supabase Auth trigger)

id (UUID, PK) — references auth.users(id)
email (TEXT)
name (TEXT)
username (TEXT)
role (ENUM: 'user', 'admin')
safety_score (INTEGER, DEFAULT 0)
notification_preferences (JSONB, DEFAULT '{"email": true, "push": false}')
created_at, updated_at (TIMESTAMPTZ)
### reports

id (UUID, PK)
user_id (UUID, FK → profiles)
location (TEXT, NOT NULL)
city (TEXT, NOT NULL)
country (TEXT, NOT NULL)
danger_type (ENUM: 'harassment', 'poor_lighting', 'theft', 'violence', 'other')
time_of_day (ENUM: 'morning', 'afternoon', 'evening', 'night', 'all_times')
description (TEXT, NOT NULL)
is_anonymous (BOOLEAN, DEFAULT false)
confirmed_count (INTEGER, DEFAULT 0)
created_at, updated_at (TIMESTAMPTZ)
### safe_spaces

id (UUID, PK)
user_id (UUID, FK → profiles)
name (TEXT, NOT NULL)
address (TEXT, NOT NULL)
city (TEXT, NOT NULL)
country (TEXT, NOT NULL)
space_type (ENUM: 'police_station', 'hospital', 'community_center', 'cafe', 'store', 'other')
created_at (TIMESTAMPTZ)
### confirmations

id (UUID, PK)
report_id (UUID, FK → reports, ON DELETE CASCADE)
user_id (UUID, FK → profiles)
created_at (TIMESTAMPTZ)
UNIQUE(report_id, user_id)
### trusted_contacts

id (UUID, PK)
user_id (UUID, FK → auth.users, ON DELETE CASCADE)
name (TEXT, NOT NULL)
phone_number (TEXT)
email (TEXT)
created_at (TIMESTAMPTZ)
Constraint: phone or email required
RLS: max 3 contacts per user
## Indexes
idx_reports_city, idx_reports_danger_type, idx_reports_time_of_day, idx_reports_created_at
idx_safe_spaces_city
idx_confirmations_report_id
idx_trusted_contacts_user_id
# Authentication & Authorization
## Auth Method
Username/password authentication via Supabase Auth. Username is stored in auth.users metadata and mapped internally to email format for Supabase compatibility.

## Session Management
JWT-based sessions managed by Supabase Auth
AuthContext provides user, profile, signInWithUsername, signUpWithUsername, signOut, refreshProfile
First registered user automatically gets admin role; subsequent users get user role
## Route Protection
RouteGuard component wraps all routes
Routes marked with public: true in routes.tsx are accessible without login (Home, Login, Signup)
All other routes redirect unauthenticated users to /login
# Business Logic
##1 Report Submission Flow
User fills report form with all required fields
On submit, insert into reports table
Increment submitter's safety_score by 10
Show success toast, redirect to /map
## Route Safety Check
User enters start point and destination
System extracts keywords from both inputs (comma-separated segments + individual words > 3 chars, excluding noise words)
Query reports with .or() filter matching keywords against city or location
If no reports match → Safety Score = 100 (Safe)
If reports match → calculate score based on number/recency of reports
Display score badge and list of unsafe areas
## Report Confirmation
Logged-in user views report card on /map
Click "Confirm" button (disabled if already confirmed)
Insert into confirmations table (unique per user+report)
Increment reports.confirmed_count
Confirmation count displayed color-coded: grey (0), yellow (1-2), red (3+)
## Safe Spaces
User clicks "Add Space" on SOS page
Fill form: name, address, city, country, space type
Insert into safe_spaces table
All users can view all safe spaces (community-shared)
# UI/UX Design
## Design System
Framework: React + Vite + TypeScript + Tailwind CSS + shadcn/ui
Color Theme: Purple-to-blue gradient hero, primary purple (#6366f1), white text on gradient, dark mode support via CSS variables
Border Radius: All buttons and inputs use rounded-full (pill-shaped) via custom btn-rounded class
Cards: White/light card backgrounds with border-2 and shadow-md/shadow-lg for depth
Icons: Lucide React icons throughout
Animations: animate-fade-in on page load, transition-smooth on hover states, hover:scale-105 on interactive elements
## Navigation
Desktop: Sticky header with logo + nav links (Home, Safe Route, Reports, SOS, Safety Tips, Profile) + user info + logout button
Tablet: Sticky header + hamburger sheet menu for navigation
Mobile: Sticky header (logo only) + fixed bottom navigation bar with 5 tabs: Home, Reports, SOS, Tips, Profile
Active nav item highlighted with primary color background
## Responsive Breakpoints
Mobile-first design with md: and lg: breakpoints
Statistics: 2-col grid on mobile, 3-col on desktop
Hero text: text-2xl mobile → text-7xl desktop
Buttons: Full-width stacked on mobile, inline on desktop
Cards: Stacked on mobile, grid on tablet+
# API & Data Flow
## Supabase Integration
All data operations use Supabase client (@/db/supabase)
Real-time subscriptions not used; data loaded on page mount via useEffect
Row Level Security (RLS) policies protect all tables
## Key Data Operations
Home stats: Count queries on reports and profiles, distinct cities from reports
Reports: Insert (ReportPage), Select with filters/sorting (MapPage)
Confirmations: Insert with ON CONFLICT handling, count grouped by report
Safe Spaces: Insert (SOSPage), Select all (SOSPage)
Trusted Contacts: CRUD with max 3 limit enforced by RLS policy
Profile: Update notification preferences, read safety score
# Error Handling & Edge Cases
Scenario	Handling
Empty report form submitted	Toast error: "Please fill in all required fields"
Unauthenticated user accesses protected page	Redirects to /login, stores redirect path in state
Weak password on signup	Toast error: "Password must be at least 6 characters"
Passwords don't match on signup	Toast error: "Passwords do not match"
Terms not agreed on signup	Toast error: "Please agree to User Agreement and Privacy Policy"
Invalid username format	Toast error: "Username can only contain letters, numbers, and underscores"
User tries to confirm same report twice	Button disabled; database enforces UNIQUE constraint
User tries to add 4th trusted contact	RLS policy blocks insert; toast error displayed
Route check with empty inputs	Toast error: "Please enter both starting point and destination"
No reports in community	Stats show 0; map shows loading then empty state
