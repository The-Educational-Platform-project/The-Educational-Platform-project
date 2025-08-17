# 📚 Educational Platform – Requirements & Tech Stack

A modern educational platform with features for **content management, student learning, assessment, scheduling, payments, and analytics**, built with a scalable and secure architecture.  

---

## 🛡️ Non-Functional Requirements

### 1. Performance
- **Response Time** → Dashboards and course pages load within **2s** under normal conditions.  
- **Video Streaming** → Adaptive bitrate streaming (144p–1080p+) with **<3s buffering**.  
- **Concurrent Users** → Supports **100+ active users** without degradation.  
- **Assignment Uploads** → Files up to **200MB** upload in **<10s** on 20 Mbps.  

### 2. Security
- **Data Encryption** → HTTPS for logins, payments, submissions.  
- **Two-Factor Authentication (2FA)** → Required for admins, optional for others.  
- **DRM Protection** → Prevents unauthorized video downloads/recordings.  
- **RBAC** → Role-based access controls.  
- **Payment Security** → Secure gateways with verification.  
- **Audit Logging** → Tracks all admin/educator changes.  

### 3. Usability
- **Intuitive UI** → <30 minutes to onboard new users.  
- **Responsive Design** → Works on desktop, tablet, mobile.  
- **Multi-Language Support** → English, Arabic at launch.  

### 4. Maintainability
- **Clean Code** → Follow coding guidelines.  
- **Documentation** → API + user docs updated with every release.  
- **Version Control** → Git (branching: feature/dev/main).  

---

## ⚙️ Functional Requirements

### 1. Content Management
- Educators can upload **videos, assignments, exams**.  
- Upload **PDFs, slides, references** as resources.  
- Courses structured into **modules**.  
- **Course prerequisites** supported.  

### 2. Student Learning & Interaction
- Download + submit **assignments/exams**.  
- Comment on videos.  
- Filter educators by **category/specialization**.  
- Search courses, lessons, assignments.  
- Join **live classes/webinars** (Zoom/Meet/WebRTC).  

### 3. Assessment & Progress Tracking
- **Assignment submission + grading** (manual & auto-grading).  
- Educator analytics → **video engagement, drop-offs**.  
- Students & educators track **progress/completion**.  

### 4. Communication & Notifications
- **WhatsApp + email** notifications.  
- Push notifications for deadlines/grades.  
- Direct messaging between students & educators.  

### 5. User Roles & Access Control
- Roles: **Admin, Educator, Student, Supervisor**.  
- Role-specific dashboards.  
- Two-factor authentication (2FA).  

### 6. Security & Content Protection
- **Watermarking** (ID, number) to prevent piracy.  
- DRM & anti-screen-recording protection.  

### 7. Payment & Monetization
- Payments: **Credit card, Fawry, Vodafone Cash**.  
- Support for **coupons & discount codes**.  

### 8. Data Analysis & Statistics Module

#### a) Data to Collect
- **User Activity** → DAU, WAU, MAU, login frequency, peak hours.  
- **Content Engagement** → Views, watch duration, assignment stats, completion rates.  
- **Assessment Performance** → Average grades, on-time vs late submissions.  
- **Communication** → WhatsApp/email/push notifications sent/opened.  
- **Revenue & Payments** → Revenue breakdown, method usage, refunds.  

#### b) Storage & Processing
- **Database Tables**: `UserActivityLog`, `VideoAnalytics`, `PaymentTransactions`.  
- **ETL Pipelines** → Kafka/RabbitMQ → PostgreSQL/Snowflake/BigQuery.  
- Batch jobs with Spark / Airflow.  

#### c) Dashboards
- **Admin** → Users, revenue trends, top courses/educators.  
- **Educator** → Student engagement, grading, performance.  
- **Student** → Progress tracking, grades, deadlines.  
- Tools: Metabase, Superset, Grafana, Recharts.  

### 9. Lecture Scheduling & Timetable
- Educators create/schedule **lectures (online/offline)**.  
- System prevents **double-booking**.  
- Personalized timetables (student/educator/admin).  
- Weekly/monthly calendar views.  
- **Room & seat availability** tracking.  
- Real-time updates with notifications (WhatsApp/email/push).  
- Analytics: room usage, attendance.  

### 10. Books Marketplace & Learner Dashboard
- **Books dashboard** → Browse & purchase.  
- Sort/filter by **subject, author, academic year**.  
- **Book details** → Description, preview, price.  
- Support **digital (PDF/ePub) & physical** books.  
- Secure payments integrated with course system.  
- **Purchase history** for learners.  
- Educator book management panel.  
- Personalized recommendations.  

---

## 🛠️ Tech Stack

### 1. Frontend
- Framework → **Next.js 14+ (App Router)**.  
- UI → **TailwindCSS + ShadCN/Headless UI**.  
- Video Player → React Player / Plyr.js (HLS, DASH, DRM).  
- i18n → `next-intl` / `next-i18next`.  
- State → Zustand / Redux Toolkit.  

### 2. Backend
- Framework → **Node.js + Express.js/NestJS**.  
- DB → **PostgreSQL + Prisma ORM**.  
- Storage → Local / **MinIO (S3-compatible)**.  
- Auth → NextAuth.js or JWT + 2FA (TOTP).  

### 3. Video Security
- Encoding → **FFmpeg (HLS streaming)**.  
- DRM → Tokenized URLs, watermarking, anti-recording.  

### 4. Real-Time Features
- Live Streaming → **WebRTC (Mediasoup/Jitsi)** or Zoom/Google Meet.  
- Messaging → WebSockets (Socket.IO).  
- Push Notifications → Web Push API (VAPID).  

### 5. Payment Handling
- APIs → Fawry, Vodafone Cash, credit card.  
- Verify payments with provider backend before access.  
- Securely log all transactions.  

### 6. Notifications & Communication
- Email → **Nodemailer + SMTP (Postfix)**.  
- WhatsApp → Business API / Baileys (unofficial).  

### 7. Deployment & Infra
- Server → Ubuntu 22.04 LTS.  
- Reverse Proxy → **Nginx**.  
- Process Manager → **PM2**.  
- Database → PostgreSQL.  
- CI/CD → GitHub Actions.  

### 8. Data Analysis Options
- **Basic (MVP):** Spring Boot + PostgreSQL + Chart.js/Recharts.  
- **Intermediate:** Spring Boot + Kafka + ClickHouse + Superset.  
- **Advanced:** Spring Boot + Kafka + Data Lake + Spark + PowerBI/Tableau.  

### 9. AI/ML Add-ons
- **Predictive Analytics** → Student dropout prediction.  
- **Recommendation Engine** → Personalized course/books.  
- **Anomaly Detection** → Fraud/suspicious login detection.  
- **Sentiment Analysis** → Analyze comments/feedback.  

---
