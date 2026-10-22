# Hawl Al-Mahatta | حول المحطة

**Discover what's around your Riyadh Metro station.**

An Arabic dynamic web application that helps Riyadh Metro riders find cafés, restaurants, landmarks, parks, and malls within walking distance of each metro station, with the walking time in minutes.

Built as the course project for **CSC457: Internet Technologies** at **King Saud University**, aligned with **Saudi Vision 2030's Quality of Life Program** and the push toward public transportation.

🔗 **Live demo:** _coming soon_

---

## Features

### Public site
- **Home page:** overview of the metro lines and featured stations
- **Stations page:** all stations, filterable by metro line (Blue, Red, Yellow)
- **Station details:** nearby places with walking time and a map link, filterable by place type
- **Suggest a place:** visitors can recommend a new place near a station
- **Dark mode** and a fully **responsive** layout for desktop and mobile
- Full **Arabic RTL** interface

### Admin area
- Secure login with PHP sessions and logout
- Dashboard to view places and visitor suggestions
- Full **CRUD** for places: add, view, edit, and delete (with confirmation)
- Success and error feedback after every operation

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5 (semantic), CSS3 (Flexbox, Grid, custom properties), JavaScript |
| Backend | PHP |
| Database | MySQL / MariaDB |
| Local server | XAMPP |

---

## Database Design

Six tables: `metro_lines`, `stations`, `station_lines`, `places`, `suggestions`, and `admins`.

Interchange stations belong to more than one line, so stations and lines have a **many-to-many** relationship through the `station_lines` junction table.

![ERD](database/Figure1-ERD-metro_db.png)

---

## Run It Locally

1. Install [XAMPP](https://www.apachefriends.org) and start **Apache** and **MySQL**.
2. Clone or download this repository into `C:\xampp\htdocs\metro`.
3. Open `http://localhost/phpmyadmin`, go to **Import**, and import `database/metro_db.sql`.
4. Copy `config.example.php` to `config.php` and add your database details.
5. Open `http://localhost/metro/index.php`.

---

## Project Structure

```
metro/
├── admin/          # Admin pages (login, dashboard, add, edit, delete)
├── css/            # style.css
├── database/       # metro_db.sql + ERD
├── images/         # Station and place images
├── includes/       # Shared header and footer
├── js/             # script.js
├── index.php       # Home
├── stations.php    # All stations
├── station.php     # Station details
└── suggest.php     # Suggest a place
```

---

## Screenshots

_Add screenshots here._

---

## Team

| Member | Contribution |
|---|---|
| Aryam Alqahtani | Database design (ERD + SQL), frontend (HTML/CSS), page templates, admin UI |
| _Name_ | Dynamic public pages (PHP), form processing, JavaScript |
| _Name_ | Authentication, sessions, admin CRUD, deployment |

---

## Image Credits

_List image sources here._
