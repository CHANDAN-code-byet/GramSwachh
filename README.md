# 🌱 GramSwachh – Rural Waste Management & Circular Economy

**Turning Rural Waste into Compost, Biogas & Value**

GramSwachh is a digital platform designed to improve rural waste management by connecting households, waste collectors, recycling units, and Gram Panchayats. The platform encourages waste segregation at source, simplifies waste collection, tracks resource recovery, and promotes sustainable waste utilization in rural communities.

---

## 🚀 Key Features
- **Household Management:** Register households, residents, farmers, and village locations.
- **Smart Waste Segregation:** Categorize waste into Wet Organic, Agricultural, Dry Plastic/Metal, Hazardous/E-Waste, etc.
- **Pickup Scheduling:** Doorstep waste collection requests.
- **Collector Interface:** View requests and verify collected waste.
- **Panchayat Admin Dashboard:** Monitor collection, segregation rates, and operations.
- **Green Points & Rewards:** Encourage responsible waste segregation.
- **Multilingual Interface:** Support for 11 Indian languages.

---

## 🛠️ Technology Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** PHP 8+ REST-style API (`api/api.php`)
- **Database:** MySQL (via XAMPP)
- **Localization:** 11 Indian languages (`locales/`)

---

## 💻 How to Run This Project Locally (For Judges)

> ⚠️ **Important:** This project requires a PHP server and MySQL database. It cannot be run directly on GitHub Pages. Please follow the steps below using XAMPP.

### Step 1: Set Up XAMPP
1. Ensure you have [XAMPP installed](https://www.apachefriends.org/index.html).
2. Open the XAMPP Control Panel and click **Start** for both **Apache** and **MySQL**.

### Step 2: Move Project Files
1. Download or clone this repository.
2. Move the entire `GramSwachh` folder into your XAMPP `htdocs` directory. 
   *(Typically located at `C:\xampp\htdocs\GramSwachh` on Windows or `/Applications/XAMPP/htdocs/GramSwachh` on Mac).*

### Step 3: Database Setup
*Good news! This project is configured to auto-initialize the database schema if it doesn't exist.*
1. Ensure MySQL is running in XAMPP.
2. The backend (`api/db.php`) will automatically create the required database and tables when you first load the app. 
3. *(Optional)* If you need to manually check the database, go to `http://localhost/phpmyadmin` and look for the database named `gramswachh_db` (or check `api/db.php` for the exact name).

### Step 4: Run the Application
1. Open your web browser.
2. Go to: `http://localhost/GramSwachh`

---

## 📁 Project Structure
```text
GramSwachh/
├── index.html              # Application entry point
├── start-server.bat        # XAMPP PHP + MySQL launcher
├── api/                    # PHP + MySQL Backend
│   ├── api.php             # API router
│   ├── db.php              # MySQL connection & schema seed
│   └── helpers.php         # Session & CSRF helpers
├── assets/
│   ├── css/styles.css      # Application styles
│   └── js/                 # Frontend logic & data
├── locales/                # 11 Language packs
└── uploads/                # Uploaded dumping evidence photos