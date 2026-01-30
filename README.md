✨ Content Gene
AI-powered content creation platform to generate engaging posts for Instagram, Twitter, LinkedIn, Reddit, TikTok, and more — all tailored from a simple title and description. Powered by Gemini API, Content Gene helps creators, marketers, and brands save time and stay consistent.

🌐 Live Demo
🔗 App: https://content-gener.onrender.com 

📌 Overview
Content Gene is an AI-based content assistant where users provide a title and description, and the platform instantly crafts optimized content for multiple platforms. It supports:

Multiple content formats: Instagram, LinkedIn, Twitter, Reddit, TikTok

Copy-paste ready results with variation in tone and length

Content history to keep track of past generations

Payment integration page (currently redirecting only, full support coming soon)

Built using React, Node.js, TypeScript, Gemini API, and MongoDB

🧠 Key Features
📝 AI Content Generator: Powered by Gemini API to generate platform-specific posts.

🔄 Multi-Platform Output: Generate social media posts tailored for each platform.

📖 Content History: Stores all past generations for quick access and reuse.

🧾 Payment Integration Ready: Payment gateway page exists (UI + redirection; logic coming soon).

📦 Clean UI: Minimal and fast interface built with TailwindCSS + Vite.

🔒 Secure Authentication: JWT-based login and protected routes.

🛠️ Tech Stack
Tech	Usage
Frontend	Next.js + Vite + TypeScript
Backend	Node.js + Express + TypeScript
AI Engine	Gemini API (Google Generative AI)
Database	MongoDB (Mongoose ODM)
Auth	JWT
Styling	Tailwind CSS
Deployment	Vercel + Render


⚙️ How It Works
🔑 User logs in or signs up.

🧠 Provides a Title and Description of the content.

🤖 Gemini API generates platform-optimized content.

📋 Output is shown in a clean, copy-friendly UI.

📜 History tab displays all past generations by user.

💳 Payment page exists and redirects to a dummy URL (upgrade support coming soon).

🚧 Roadmap
 Generate content for all major platforms

 Save generation history per user

 User login/signup

 Basic payment redirect page

 Stripe / Razorpay full payment integration

 User plan system (Free vs Pro)

 Export as CSV/Docs

 AI tone selection (Funny, Professional, Casual, etc.)

🔐 Authentication
Login / Signup via JWT

Auth middleware protects all user-specific endpoints

🧪 Environment Variables
Backend .env file

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key


🤝 Contributing
Feel free to open issues or PRs. If you want to improve the content quality logic, design the UI better, or help implement full payments — contributions are welcome.
