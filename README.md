

## AI-Powered Academic Performance & Guidance Platform

AcadBoost AI is a full-stack web application that helps students improve their academic performance through AI-driven insights and personalized learning recommendations. The platform analyzes student scores, identifies weak areas, and generates customized study roadmaps, timetables, and learning resources.

---

## Features

### Student & Faculty Authentication

* Secure login and registration using JWT authentication.
* Role-based access for students and faculty.
* Password encryption using bcrypt.

### Academic Performance Tracking

* Track scores across:

  * Operating Systems (OS)
  * Computer Networks (CN)
  * Database Management Systems (DBMS)
  * Object-Oriented Programming (OOPS)
  * Data Structures & Algorithms (DSA)
  * Quantitative Aptitude (QA)
* Performance classification as High, Medium, or Low.

### AI-Powered Chatbot

* Provides academic guidance and performance insights.
* Answers student queries related to subjects and study plans.
* Generates personalized recommendations using LLaMA models.

### Personalized Study Roadmaps

* Subject-wise study plans based on performance.
* Weekly goals and improvement strategies.
* Focus on weak topics and skill development.

### AI Study Timetable

* Generates Daily, Weekly, and Monthly study schedules.
* Allocates more study time to weaker subjects.
* Includes realistic study sessions and breaks.

### Learning Resources

* Curated study materials and practice platforms.
* Recommended YouTube playlists, notes, and tutorials.
* Subject-specific learning resources.

### Analytics Dashboard

* Visual representation of academic performance.
* Subject-wise comparison charts.
* Progress tracking and score trends.

### Faculty Management

* View and update student marks.
* Automatic recalculation of performance levels.
* Manage academic records efficiently.

---

## Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* Recharts
* Framer Motion
* Axios

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcrypt

### Database

* MongoDB Atlas
* Mongoose

### AI Integration

* Groq API
* LLaMA 3.3 70B
* LLaMA 3.1 8B

---

## System Workflow

1. Student registers and logs in.
2. Academic scores are stored in MongoDB.
3. The system analyzes subject performance.
4. AI generates:

   * Study Roadmaps
   * Study Timetables
   * Learning Resources
   * Performance Insights
5. Students monitor progress through an interactive dashboard.

---

## Project Structure

```text
AcadBoostAI/
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
│
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd AcadBoostAI
```

### Install Backend Dependencies

```bash
cd server
npm install
```

### Install Frontend Dependencies

```bash
cd ../client
npm install
```

---

## Environment Variables

Create a `.env` file inside the `server` folder:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=3000
JWT_SECRET=your_jwt_secret
GROQ_API_KEY=your_groq_api_key
```

---

## Run the Project

### Start Backend Server

```bash
cd server
node server.js
```

### Start Frontend

```bash
cd client
npm run dev
```

Frontend: http://localhost:5173

Backend: http://localhost:3000

---

## Future Enhancements

* Real-time performance monitoring
* Attendance tracking
* Assignment management
* AI-powered mock tests
* Mobile application support

---

## Author

**Adarsh Pendyala**

B.Tech CSE (Data Science)
VNR Vignana Jyothi Institute of Engineering and Technology

---

## License

This project is developed for educational and research purposes.
