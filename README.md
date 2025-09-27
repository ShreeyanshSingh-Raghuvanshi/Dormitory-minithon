DormSpace 🏠 - Premium Dormitory Management Platform
DormSpace is a modern web application built with React and Vite designed to connect students with premium dormitory spaces and provide property owners with a powerful management tool. The application features a dynamic, dark-themed UI enhanced with various animations using framer-motion and gsap.

🚀 Features
General
Authentication: Secure login and signup for both renters (students) and owners.

User Roles: Dedicated dashboards for Renter and Owner roles.

Modern UI: Dark-themed, glass-morphism aesthetic built with Tailwind CSS.

Animations: Smooth, interactive animations using framer-motion and gsap.

Scroll Effects: Custom scrolling effects for engaging content presentation.

Renter Features
Find Room: Filterable and searchable room listings with map integration.

Room Details: Comprehensive view of room information, amenities, and owner details.

Booking Workflow: Multi-step modal for reserving a room.

Contact Owner: Dedicated messaging form to contact property owners.

Video Call Integration: Real-time video call feature with ZegoCloud for room viewings.

My Bookings: Manage active, completed, and cancelled room reservations.

Owner Features
Listings Management: View, edit, activate/deactivate, and delete property listings.

Add/Edit Listing: Multi-step form for creating or modifying a room listing.

Performance Metrics: Dashboard with key stats like total listings, views, and ratings.

Animated Profile Card: Interactive 3D tilt profile card on the listings page for a premium look.

Review Management: View and respond to tenant reviews.

🛠️ Tech Stack
Frontend: React (Vite)

Styling: Tailwind CSS, PostCSS

Animation: framer-motion, gsap

Routing: react-router-dom

State/Context: Custom React Context (AuthContext)

Maps: @react-google-maps/api (Google Maps) and react-leaflet (OpenStreetMap)

Video Calls: @zegocloud/zego-uikit-prebuilt

Utilities: lucide-react (icons), react-hot-toast (notifications), clsx, tailwind-merge.

⚙️ Project Structure
Dorm-Minithon/
├── public/
│   ├── ... various image assets (.jpg, .png)
├── src/
│   ├── components/
│   │   ├── CardSwap.jsx        // 3D Card stacking/swapping component (GSAP)
│   │   ├── ElectricBorder.jsx    // Electric border animation component
│   │   ├── FlowingMenu.jsx       // Scrolling flow menu component
│   │   ├── GoogleMapComponent.jsx // Wrapper for Google Maps
│   │   ├── Navbar.jsx            // Main navigation bar
│   │   ├── ProfileCard.jsx       // 3D Profile Card animation
│   │   ├── ScrollStack/          // Folder for ScrollStack components
│   │   ├── VideoCall.jsx         // ZegoCloud video call integration
│   │   ├── ... other modal and helper components
│   ├── context/
│   │   └── AuthContext.jsx       // Authentication context (login, signup, user)
│   ├── pages/
│   │   ├── AddListing.jsx        // Multi-step form for adding/editing a room
│   │   ├── ContactOwner.jsx      // Form for contacting a room owner
│   │   ├── FindRoom.jsx          // Room search and filter page
│   │   ├── Home.jsx              // Landing page with hero section
│   │   ├── ListRooms.jsx         // Owner's page to view and manage listings (Updated)
│   │   ├── Login.jsx             // Login page
│   │   ├── Profile.jsx           // User profile management
│   │   ├── RoomDetails.jsx       // Detailed view of a single room
│   │   └── ... other pages
│   ├── App.jsx                   // Main application router (Updated)
│   └── main.jsx                  // Entry point
├── .gitignore
├── package.json
├── tailwind.config.js
└── vite.config.js
💻 Getting Started
Prerequisites
Node.js (version 18 or later recommended)

npm or yarn

Installation
Clone the repository:

Bash

git clone <repository-url>
cd Dorm-Minithon
Install dependencies:

Bash

npm install
# or
yarn install
Set up API Keys:
The project uses Google Maps. You need to replace the placeholder API key in src/components/GoogleMapComponent.jsx.

JavaScript

// src/components/GoogleMapComponent.jsx
googleMapsApiKey: "AIzaSyA-3UmIr_D-BMRn0DsUzixr5NqECG-TWPk" // <-- REPLACE with your Google Maps API key
The project also uses ZegoCloud for video calls. The credentials are set in src/components/VideoCall.jsx:

JavaScript

// src/components/VideoCall.jsx
const appID = 1178899649; // Your AppID
const serverSecret = "6eabe53dc933175359a7d7468edeab02"; // Your Server Secret
(Note: These are mock/test credentials and should be replaced with your actual ZegoCloud credentials in a production environment)

Running the Application
Start the development server:

Bash

npm run dev
# or
yarn dev
The application will be available at http://localhost:3000 (as configured in vite.config.js).

🔑 Demo Credentials
The application uses local storage for simulated authentication. You can log in with the following demo users:

Role	Email	Password
Owner	owner@demo.com	password123
Renter	renter@demo.com	password123
