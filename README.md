# 🌍 Travel Tracker App

A full-stack web application to track the countries visited by different family members. Each user (family member) can select visited countries, visualize them on a map, and customize their profile with a unique color.

---

## ✨ Features

- 🌐 Interactive world map to visualize visited countries
- 👨‍👩‍👧‍👦 Multi-user support (add and switch between users)
- 🎨 Pick a unique color for each user
- 📦 PostgreSQL database integration
- 🗺 Country search and dynamic coloring
- ⚡ Built with Express and EJS templates
- 💅 Fully responsive with custom CSS styling

---

## 🖼 Screenshots

| Map View | Add User |
|----------|----------|
| ![Map](./screenshots/map-view.png) | ![Add User](./screenshots/add-user.png) |

---

## 🛠 Tech Stack

### Frontend
- HTML5 / CSS3
- JavaScript
- EJS (Embedded JavaScript Templates)

### Backend
- Node.js
- Express
- PostgreSQL
- pg module

---

## 📁 Project Structure

```bash
project/
├── public/
│ └── styles/
│ ├── main.css
│ └── new.css
├── views/
│ ├── index.ejs
│ └── new.ejs
├── .env
├── server.js
└── README.md
```

---

## 🧑‍💻 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/travel-tracker.git
cd travel-tracker
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Environment Variables

Create a .env file in the root directory with the following:

```bash
PG_USER=your_postgres_user
PG_HOST=localhost
PG_DATABASE=travel_tracker
PG_PASSWORD=your_password
PG_PORT=5432
```

4. Set Up PostgreSQL Database

Run the following SQL to set up the schema:

```bash
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  color VARCHAR(50)
);

CREATE TABLE countries (
  country_code VARCHAR(10) PRIMARY KEY,
  country_name VARCHAR(255)
);

CREATE TABLE visited_countries (
  user_id INTEGER REFERENCES users(id),
  country_code VARCHAR(10) REFERENCES countries(country_code)
);
```

📌 Note: Populate the countries table with data. You can use a dataset or import from a CSV.

### 5. Start the Server

```bash
node server.js
```

Visit http://localhost:3000

## 🧪 Features in Detail
### 🌍 World Map

Each country highlights with the selected user's color

Uses id of country shapes for dynamic fill color

### 👤 User Management

Add a new user with name and color

Switch between users using radio-style tabs

### ➕ Add Visited Country

Input country name (case-insensitive)

Auto-matches and stores country code in DB

## 📚 Dependencies

Express

body-parser

pg

dotenv

EJS

## 🎯 Future Improvements

Add authentication (login/signup)

Display visited countries as a list

Add notes or photos per country

View user stats / charts

Mobile map zoom and pan

## 🤝 License

MIT License

## 💬 Acknowledgments

Country map and codes adapted from [Open Data Sources]

Built as part of a learning project on full-stack development

## 🧡 Author

Developed with 💻 and ☕ by Sandeep Rana
