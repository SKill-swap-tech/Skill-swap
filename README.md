# Skill-swap
# SkillSwap: A Peer-to-Peer Skill Exchange Platform

SkillSwap is a fully functional, production-quality web application built with Next.js, Firebase, and Genkit. It serves as a peer-to-peer skill exchange platform where users can teach skills they know and learn skills they want, creating a community of mutual learning without direct monetary exchange. The platform is gamified with a virtual currency ("SkillCoins") and features AI-powered tools to enhance the user experience.

This project was built to demonstrate the capabilities of modern web development stacks and AI integration for creating complex, real-world applications.

## Key Features

### 1. 🏠 Landing & Static Pages
-   **Home Page (`/`)**: A modern, engaging landing page with sections for "How it Works," "Features," and "Skill Categories."
-   **About, Contact, Terms**: Standard static pages with a consistent layout.

### 2. 🔐 User Authentication
-   **Signup & Login**: Secure user registration and login with email/password, Google, and Apple.
-   **Password Management**: Features "Forgot Password," password confirmation, and a "show password" toggle.
-   **Session Persistence**: A "Remember me" feature for keeping users logged in.

### 3. 🖥️ Dashboard & Core UX
-   **Main Dashboard (`/dashboard`)**: A personalized hub displaying key stats (Skill Coins, active swaps), a list of current skill swaps, and a recent activity feed.
-   **Collapsible Sidebar**: A modern, responsive sidebar for easy navigation through the dashboard.

### 4. 👤 User Profiles & Interaction
-   **Editable User Profiles (`/dashboard/profile`)**: Users can edit their name, bio, avatar, and manage their skills and portfolio.
-   **Public Profiles (`/dashboard/profile/[userId]`)**: A view-only version of user profiles, displaying their skills, portfolio, and reviews.
-   **Dynamic User Matching (`/dashboard/match`)**: A page to discover other users, fetched from the database, with search functionality.
-   **Review System**: Users can leave ratings and reviews for others after a skill swap.

### 5. 💬 Community & Scheduling
-   **Real-time Messaging (`/dashboard/messages`)**: A full-featured chat application using Firestore for real-time communication between users.
-   **Community Hub (`/dashboard/community`)**: A forum-style page where users can create posts and view a feed of all community discussions.
-   **Class Scheduling (`/dashboard/classes`)**: A dynamic calendar to view and manage scheduled classes, complete with conflict warnings.
-   **Simulated Meeting Page (`/dashboard/meeting`)**: A page that simulates a video call, requesting camera/mic permissions and featuring a 90-minute countdown timer.

### 6. ✨ AI-Powered Features (with Genkit)
-   **AI Suggestions (`/dashboard/suggestions`)**: An AI-driven page that analyzes a user's profile and provides personalized suggestions for new skills and profile improvements.
-   **AI Skill Tests (`/dashboard/skill-test`)**: A feature where users can take an AI-generated multiple-choice quiz on a selected skill and receive a score and feedback.

### 7. 🚀 Gamification & Monetization
-   **Skill Coins System (`/dashboard/skill-coins`)**: Users earn "SkillCoins" for activities, which can be redeemed in a mock gift card shop.
-   **Premium Subscription (`/dashboard/premium`)**: A page outlining the benefits of a premium plan, with a dummy payment flow.
-   **Premium Features**:
    -   **Class Recordings (`/dashboard/recordings`)**: A premium-only section to view recordings of past classes.
    -   **Transaction History (`/dashboard/history`)**: A page visible only to premium users to view past payments.
    -   **Free Certificates**: Premium members receive course completion certificates for free, while regular users can purchase them for a fixed price (₹89).

## Technology Stack

-   **Framework**: Next.js with App Router
-   **Language**: TypeScript
-   **Styling**: Tailwind CSS
-   **UI Components**: ShadCN UI
-   **Authentication & Database**: Firebase (Authentication and Firestore)
-   **AI Features**: Genkit (using models like Gemini)

## Getting Started

To run this project locally:

1.  **Clone the repository:**
    ```bash
    git clone [repository-url]
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Set up Firebase:**
    -   Create a Firebase project.
    -   Enable Firebase Authentication (with Email/Password, Google, and Apple providers).
    -   Enable Firestore Database.
    -   Get your Firebase project configuration and add it to `src/lib/firebase.ts`.
4.  **Set up Genkit (for AI features):**
    -   Obtain an API key for your chosen AI provider (e.g., Google AI Studio).
    -   Set up the necessary environment variables for Genkit.
5.  **Run the development server:**
    ```bash
    npm run dev
    ```
    Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
