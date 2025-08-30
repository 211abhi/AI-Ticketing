# 🎟️ AI-Ticket-Assistant  

## Overview  
An AI-powered ticket management system designed to streamline support operations. It automatically categorizes, prioritizes, and routes tickets to the right moderators, reducing manual overhead and improving response times.  

Built with **Node.js, Express, MongoDB, and AI integration**, it also supports role-based access control, background job processing, and automated email notifications.  

---

## 🚀 Key Features  

### 🧠 AI-Powered Processing  
- Automatic ticket categorization  
- Smart priority assignment  
- AI-generated suggestions/notes for moderators  
- Skill-based routing to the most suitable moderator  

### 👨‍💼 Moderator & User Management  
- Role-based access control (User, Moderator, Admin)  
- Moderator skill management  
- JWT-based secure authentication  

### ⚡ Smart Automation  
- Background event-driven architecture  
- Auto-email notifications  
- Fallback assignment to admin if no moderator is available  

---

## 🛠️ Tech Stack  
- **Backend**: Node.js, Express  
- **Database**: MongoDB  
- **Authentication**: JWT  
- **Background Jobs**: Inngest  
- **AI Integration**: Gemini API  
- **Email**: Nodemailer (Mailtrap for dev)  

---

## ⚙️ Setup & Installation  

1. **Clone repo & install dependencies**  
   ```bash
   git clone <your-repo-url>
   cd ai-ticket-assistant
   npm install
   ```  

2. **Configure environment variables**  
   Create a `.env` file in the root:  
   ```env
   MONGO_URI=your_mongodb_uri  
   JWT_SECRET=your_jwt_secret  
   MAILTRAP_SMTP_HOST=your_mailtrap_host  
   MAILTRAP_SMTP_PORT=your_mailtrap_port  
   MAILTRAP_SMTP_USER=your_mailtrap_user  
   MAILTRAP_SMTP_PASS=your_mailtrap_password  
   GEMINI_API_KEY=your_gemini_api_key  
   APP_URL=http://localhost:3000  
   ```  

3. **Run the servers**  
   ```bash
   npm run dev          # Main server
   npm run inngest-dev  # Background job server
   ```  

---

## 📡 API Endpoints  

### Authentication  
- `POST /api/auth/signup` – Register user  
- `POST /api/auth/login` – Login and get JWT  

### Tickets  
- `POST /api/tickets` – Create a ticket  
- `GET /api/tickets` – List user’s tickets  
- `GET /api/tickets/:id` – Get ticket details  

### Admin  
- `GET /api/auth/users` – Get all users (Admin only)  
- `POST /api/auth/update-user` – Update roles & skills (Admin only)  

---

## 🔄 Workflow  

1. **Ticket created** → Stored in DB  
2. **AI analysis** → Classifies, prioritizes, generates notes  
3. **Moderator assignment** → Skill match or fallback to Admin  
4. **Notification** → Email sent with details  

---

## 📚 Dependencies  
- `express`  
- `mongoose`  
- `jsonwebtoken`  
- `bcrypt`  
- `nodemailer`  
- `cors`  
- `dotenv`  
- `inngest`  
- `@inngest/agent-kit`  

---

## 👤 About This Project  
I customized and extended the original concept of an AI-driven ticketing system to demonstrate **backend system design, AI integration, and automation**.  
This project highlights my ability to work with **event-driven systems, role-based authentication, and AI-powered automation**—relevant skills for building real-world scalable apps.  
