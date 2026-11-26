# Blood-Donor-Finder
A responsive web app where people can register as blood donors and others can search by blood group and city. It runs fully in the browser with no backend.
Why this project

In an emergency, finding a matching blood donor often happens through scattered WhatsApp messages and phone calls. This project puts donors in one searchable place and shows who is actually eligible to donate right now.

Features
Search by blood group and city. Tap a blood group chip and type a city.
Compatible group matching. Searching for A+ also shows A-, O+ and O- donors, based on real blood compatibility rules.
Donation eligibility check. Donors who gave blood in the last 90 days are marked "Eligible again in N days", and eligible donors are listed first.
Donor registration form with validation:
Age between 18 and 65
Valid 10-digit Indian mobile number (starts with 6 to 9)
Duplicate mobile number check
Last donation date can't be in the future
One-tap calling with tel: links on mobile.
Mark donated today and Remove actions on each donor.
Data saved in the browser with localStorage, so donors stay after a refresh.
Responsive layout for phones and desktops, with automatic dark mode.
Accessible: semantic HTML, ARIA labels, live regions, and keyboard-visible focus.
Tech stack
Area	Details
HTML5	Semantic elements, forms, ARIA attributes
CSS3	Variables, Grid, Flexbox, media queries, dark mode, clamp()
JavaScript (ES6+)	DOM manipulation, array methods, template literals, event delegation, debouncing, regex, try/catch
Browser APIs	localStorage, tel: links
Getting started

No installation or build step is needed.

bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/blood-donor-finder.git

# 2. Go into the folder
cd blood-donor-finder

# 3. Open index.html in your browser

You can also just double-click index.html.

Project structure
blood-donor-finder/
├── index.html    # Page structure and JavaScript logic
├── style.css     # All styling, including responsive layout and dark mode
├── README.md     # Project documentation
└── screenshot.png (add your own)
How it works
On load, the app reads donors from localStorage, or uses sample data the first time.
Every search change (blood group, city, compatibility checkbox) re-runs a single render() function.
render() filters donors, sorts eligible ones first, and draws the donor cards.
Card buttons use event delegation, so one listener handles every Remove and Donated button.
City search is debounced (200 ms), so filtering doesn't run on every keystroke.
User input is escaped before display to prevent XSS.
Blood compatibility used
Patient needs	Compatible donors
A+	A+, A-, O+, O-
A-	A-, O-
B+	B+, B-, O+, O-
B-	B-, O-
AB+	All groups
AB-	A-, B-, AB-, O-
O+	O+, O-
O-	O-

This is a learning project. Always confirm compatibility and donor health with a medical professional or a licensed blood bank.

Limitations
Data is stored only in the current browser, so donors are not shared between users.
Phone numbers are shown publicly and there is no login or verification.
The included sample donors and phone numbers are fake.
Future improvements
[ ] Backend with Node.js, Express and MongoDB so data is shared
[ ] Donor login and OTP verification
[ ] "Request blood" posts with urgency levels
[ ] Sort by distance using the Geolocation API
[ ] Offline support with a service worker
[ ] Unit tests for the eligibility and search logic
Deploy on GitHub Pages
Push the project to a GitHub repository.
Go to Settings → Pages.
Under Source, choose the main branch and the / (root) folder.
Save, and your site will be live at https://YOUR-USERNAME.github.io/blood-donor-finder/.
Author

Your Name

GitHub: @YOUR-USERNAME
LinkedIn: your-profile
License

This project is open source and available under the MIT License.
