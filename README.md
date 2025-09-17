# 🗺️ Mapty – Map Your Workouts

Mapty is a **JavaScript-based web application** that lets you log and visualize your workouts (Running & Cycling) on an interactive map.  
Built with **Leaflet.js** for mapping and browser **Geolocation API**, it provides a clean interface to track, store, and revisit your workout history.
You can access web page [here](https://sagarv2522.github.io/MapHabit/)

## 🚀 Features

- 🌍 **Geolocation** – Detects your current location automatically.  
- 🏃‍♂️ **Log Workouts** – Add Running or Cycling workouts with distance, duration, and metrics (cadence/elevation).  
- 📍 **Interactive Map** – Visualize workouts on the map with custom markers and popups.  
- 📑 **Workout List** – Workouts displayed in a sidebar with details and icons.  
- 🔄 **Persistence** – All workouts saved in **LocalStorage**, available even after reloading.  
- 📌 **Click-to-Add** – Add workouts by simply clicking on the map.  
- 🎯 **Re-center Map** – Click on a workout in the list to zoom into its location.  


## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Map Library:** [Leaflet.js](https://leafletjs.com/)
- **Data Storage:** LocalStorage API
- **Fonts:** Google Fonts (Manrope)
- **Tools:** Git, VS Code


## ⚡ Installation & Usage

1. Clone the repository:
   bash
   git clone https://github.com/yourusername/mapty.git
   cd mapty

2. Open `index.html` in your browser.
   (No server setup required — works as a static project.)

3. Allow **location access** when prompted.

4. Click anywhere on the map to log a new workout!

## 📚 How It Works

* The app retrieves your **current location** using the Geolocation API.
* When you click on the map, a **form** appears to log workout details.
* Depending on workout type:

  * Running → Cadence & Pace calculated.
  * Cycling → Elevation & Speed calculated.
* The workout is added to both:

  * The **map** as a marker + popup.
  * The **sidebar list** with details.
* Data is stored in **LocalStorage** for persistence.

## 🔮 Possible Improvements

* User authentication & cloud storage (instead of LocalStorage).
* Edit/Delete workouts.
* Filter & sort workouts (by type, date, distance, etc.).
* Mobile-first responsive design.

