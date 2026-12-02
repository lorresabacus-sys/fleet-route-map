<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fleet Route Tracker</title>

<link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">

<style>
html, body, #map {
  height: 100%;
  width: 100%;
  margin: 0;
  font-family: Arial, sans-serif;
}

#panel {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 1000;
  background: white;
  padding: 14px;
  border-radius: 9px;
  width: 230px;
  box-shadow: 0 2px 10px #999;
}

#panel b {
  font-size: 17px;
}

#status {
  margin-top: 10px;
  font-size: 13px;
  color: #333;
}

button {
  margin-top: 10px;
  padding: 8px 12px;
  border: none;
  border-radius: 5px;
  background: #1976d2;
  color: white;
  cursor: pointer;
}

#resetBtn {
  background: #666;
}
</style>
</head>

<body>

<div id="panel">
  <b>Fleet Route Tracker</b>
  <div id="status">Loading route...</div>
  <button onclick="resetRoute()" id="resetBtn">
    Reset
  </button>
</div>

<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

// ===================================
// 1. GET APP SHEET URL PARAMETERS
// ===================================

const params = new URLSearchParams(window.location.search);

function getCoordinate(value) {
  if (!value) return null;

  const parts = value.split(",").map(Number);

  if (
    parts.length !== 2 ||
    !Number.isFinite(parts[0]) ||
    !Number.isFinite(parts[1]) ||
    Math.abs(parts[0]) > 90 ||
    Math.abs(parts[1]) > 180
  ) return null;

  return [parts[0], parts[1]];
}

const origin = getCoordinate(params.get("o"));
const destination = getCoordinate(params.get("d"));
const vehicleStart = getCoordinate(params.get("v"));

// ===================================
// 2. INITIALIZE FREE OPENSTREETMAP
// ===================================

const map = L.map("map").setView([10.3157, 123.8854], 12);

L.tileLayer(
  "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
  {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap contributors'
  }
).addTo(map);

// ===================================
// 3. ROUTE VARIABLES
// ===================================

let routeCoordinates = [];
let cumulativeDistance = [];
let totalDistance = 0;

let routeLine = null;
let truckMarker = null;
let loadingMarker = null;
let deliveryMarker = null;

let currentDistance = 0;

// ===================================
// 4. DISTANCE CALCULATION
// ===================================

function distanceBetween(a, b) {
  return map.distance(
    L.latLng(a[0], a[1]),
    L.latLng(b[0], b[1])
  );
}

// ===================================
// 5. LOAD FREE OSRM ROUTE
// ===================================

async function loadRoute() {

  if (!origin || !destination) {
    document.getElementById("status").textContent =
      "Error: Missing loading or delivery coordinates. Check URL parameters o and d.";
    return;
  }

  try {

    document.getElementById("status").textContent =
      "Calculating road route...";

    const url =
      "https://router.project-osrm.org/route/v1/driving/" +
      origin[1] + "," + origin[0] + ";" +
      destination[1] + "," + destination[0] +
      "?overview=full&geometries=geojson";

    const response = await fetch(url);
    const data = await response.json();

    if (!response.ok || data.code !== "Ok" ||
        !data.routes || !data.routes.length) {
      throw new Error(data.message || "Route unavailable");
    }

    routeCoordinates = data.routes[0].geometry.coordinates.map(
      point => [point[1], point[0]]
    );

    totalDistance = data.routes[0].distance;

    cumulativeDistance = [0];

    for (let i = 1; i < routeCoordinates.length; i++) {
      cumulativeDistance[i] =
        cumulativeDistance[i - 1] +
        distanceBetween(
          routeCoordinates[i - 1],
          routeCoordinates[i]
        );
    }

    routeLine = L.polyline(routeCoordinates, {
      color: "#1976D2",
      weight: 6,
      opacity: 0.85
    }).addTo(map);

    loadingMarker = L.marker(origin)
      .addTo(map)
      .bindPopup("Loading Point");

    deliveryMarker = L.marker(destination)
      .addTo(map)
      .bindPopup("Delivery Point");

    truckMarker = L.marker(vehicleStart || origin)
      .addTo(map)
      .bindPopup("Truck Location");

    map.fitBounds(routeLine.getBounds(), {
      padding: [40, 40]
    });

    document.getElementById("status").textContent =
      "Route ready | " +
      (totalDistance / 1000).toFixed(2) + " km";

    if (vehicleStart) {
      setVehiclePosition(vehicleStart[0], vehicleStart[1]);
    }

  } catch (error) {

    document.getElementById("status").textContent =
      "Error: " + error.message;

  }
}

// ===================================
// 6. UPDATE LIVE TRUCK POSITION
// ===================================

window.setVehiclePosition = function(lat, lng) {

  if (!routeCoordinates.length || !truckMarker) return;

  const actualPosition = [Number(lat), Number(lng)];

  if (
    !Number.isFinite(actualPosition[0]) ||
    !Number.isFinite(actualPosition[1]) ||
    Math.abs(actualPosition[0]) > 90 ||
    Math.abs(actualPosition[1]) > 180
  ) return;

  let nearestIndex = 0;
  let nearestDistance = Infinity;

  for (let i = 0; i < routeCoordinates.length; i++) {

    const distance = distanceBetween(
      actualPosition,
      routeCoordinates[i]
    );

    if (distance < nearestDistance) {
      nearestDistance = distance;
      nearestIndex = i;
    }
  }

  currentDistance = cumulativeDistance[nearestIndex];

  // Show actual GPS position
  truckMarker.setLatLng(actualPosition);

  // Remove the portion of route already travelled
  const remainingRoute = [
    actualPosition,
    ...routeCoordinates.slice(nearestIndex + 1)
  ];

  routeLine.setLatLngs(remainingRoute);

  const remainingKm =
    Math.max(0, totalDistance - currentDistance) / 1000;

  document.getElementById("status").textContent =
    "Remaining: " + remainingKm.toFixed(2) + " km";

};

// ===================================
// 7. RESET ROUTE
// ===================================

window.resetRoute = function() {

  if (!routeCoordinates.length) return;

  currentDistance = 0;

  routeLine.setLatLngs(routeCoordinates);

  truckMarker.setLatLng(origin);

  map.fitBounds(routeLine.getBounds(), {
    padding: [40, 40]
  });

  document.getElementById("status").textContent =
    "Route reset | " +
    (totalDistance / 1000).toFixed(2) + " km";

};

// ===================================
// 8. START
// ===================================

loadRoute();

</script>

</body>
</html>
