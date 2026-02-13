# 🍕 Pizza Store Locator – Interactive Map App  

An interactive **Pizza Outlet Locator Web Application** built using:

- Leaflet.js  
- OpenStreetMap  
- HTML, CSS & Vanilla JavaScript  
- GeoJSON data  

This app displays multiple pizza store locations across India on an interactive map.  
Users can click store names from a sidebar or interact directly with map markers to view store details and contact information.

---

## 🚀 Features  

- Interactive map powered by Leaflet.js  
- Custom store markers with icon  
- Scrollable store list sidebar  
- Smooth flyTo() animation when clicking store  
- Clickable phone number inside popup  
- Styled popup UI with custom theme  
- Responsive layout  
- Store data loaded dynamically from GeoJSON  

---

## 🛠️ Tech Stack  

- **HTML5**  
- **CSS3**  
- **JavaScript (Vanilla)**  
- **Leaflet.js**  
- **GeoJSON**  

---

## 📂 Project Structure  

```
Pizza-Store-Locator/
│── index.html
│── style.css
│── main.js
│── stores.js
└── icon.png
```

---

## ⚙️ How It Works  

### 1️⃣ Map Initialization  
```
const map = L.map('map',{
    center: [22.9074872, 79.07306671],
    zoom: 5
});
```

### 2️⃣ GeoJSON Store Data  
Each store is defined as a GeoJSON feature with coordinates and properties like name, address, and phone number.

### 3️⃣ Sidebar Interaction  
Clicking a store from the sidebar triggers a smooth flyTo animation and opens the popup automatically.

### 4️⃣ Custom Marker  
```
var custom_icon = L.icon({
    iconUrl: "icon.png",
    iconSize: [30,40]
});
```

### 5️⃣ Styled Popup  
Popup displays:
- Store Name  
- Address  
- Click-to-call phone number  

---

## ▶️ How to Run  

1. Download or extract the project  
2. Ensure Leaflet resources are included  
3. Open `index.html` in your browser  
4. Click any store to explore  

No server required.

---

## 📌 Learning Outcomes  

- Working with Leaflet.js  
- Using GeoJSON data  
- Dynamic DOM rendering  
- Custom markers & popups  
- Smooth map animations  

---

## 📌 Future Enhancements  

- Store search functionality  
- Category filtering  
- User location detection  
- Route direction integration  
- Marker clustering  
- Dark mode theme  

---

## 📄 License  

MIT License — free to use and modify.

---

## 👤 Author  

**Debashis Patra**
