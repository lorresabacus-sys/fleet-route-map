<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fleet Route Tracker</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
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

  width: 270px;

  box-shadow: 0 2px 10px rgba(0,0,0,0.2);

}

#panel b { font-size: 17px; }

#status {

  margin-top: 10px;

  font-size: 13px;

  color: #333;

  line-height: 1.4;

}

#gpsStatus {

  margin-top: 6px;

  font-size: 12px;

  color: #1a73e8;

}

#sheetStatus {

  margin-top: 6px;

  font-size: 11px;

  color: #555;

}

.btn-row {

  display: flex;

  gap: 8px;

  margin-top: 10px;

}

button {

  padding: 8px 12px;

  border: none;

  border-radius: 5px;

  background: #1976d2;

  color: white;

  cursor: pointer;

  font-size: 12px;

}

#resetBtn { background: #666; }

#tripLog {

  display: none;

  margin-top: 10px;

  padding: 10px;

  border-radius: 6px;

  background: #f1f8f4;

  border: 1px solid #188038;

  font-size: 12px;

  line-height: 1.5;

}

#tripLog h4 {

  margin: 0 0 6px 0;

  font-size: 14px;

  color: #188038;

}

#tripLog table { width: 100%; border-collapse: collapse; }

#tripLog td { padding: 2px 0; }

#tripLog td:last-child { text-align: right; font-weight: bold; }
</style>
</head>
<body>
 
<div id="panel">
<b>Fleet Route Tracker</b>
<div id="status">Loading route...</div>
<div id="gpsStatus">Locating GPS...</div>
<div id="sheetStatus">Sheet sync: Waiting for route...</div>
 
  <div id="tripLog">
<h4>Trip Log</h4>
<table>
<tr><td>Start</td><td id="logStart">-</td></tr>
<tr><td>Arrival</td><td id="logEnd">-</td></tr>
<tr><td>Duration</td><td id="logDuration">-</td></tr>
<tr><td>Distance travelled</td><td id="logTraveled">-</td></tr>
<tr><td>Planned route</td><td id="logPlanned">-</td></tr>
</table>
</div>
 
  <div class="btn-row">
<button onclick="manualSaveDistance()" id="saveBtn">Save KM</button>
<button onclick="resetRoute()" id="resetBtn">Reset</button>
</div>
</div>
 
<div id="map"></div>
 
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>

// ===================================

// 0. GOOGLE APPS SCRIPT WEB APP URL

// ===================================

const GOOGLE_SHEET_WEBAPP_URL = "https://script.google.com/macros/s/AKfycbzi8HebLj59GpkORG4jvFlMGC91RWJ5c5NluDamK7CMgZ5tmGrONC5y2Ngbz3K5df0UNA/exec%22;
 
// ===================================

// 1. GET URL PARAMETERS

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
 
const tripId = params.get("tripId");

const origin = getCoordinate(params.get("o"));

const destination = getCoordinate(params.get("d"));

const vehicleStart = getCoordinate(params.get("v"));
 
// ===================================

// 2. INITIALIZE FREE OPENSTREETMAP

// ===================================

const map = L.map("map").setView([10.3157, 123.8854], 12);
 
L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {

  maxZoom: 19,

  attribution: '&copy; OpenStreetMap contributors'

}).addTo(map);
 
// ===================================

// 3. ROUTE, GPS & TRIP VARIABLES

// ===================================

let routeCoordinates = [];   // planned road geometry (OSRM)

let plannedDistanceM = 0;    // planned road distance in meters

let plannedRouteLine = null; // planned route - NOT added to map during trip

let routeLine = null;        // route line - hidden while en route, shown on arrival

let truckMarker = null;

let loadingMarker = null;

let deliveryMarker = null;

let myLocationMarker = null;

let accuracyCircle = null;

let latestGpsPosition = null;

let latestComputedKm = null;

let lastRerouteTime = 0;

let lastRerouteOrigin = null;

let isRerouting = false;
 
// Trip log state

let trip = newTrip();
 
function newTrip() {

  return {

    startedAt: Date.now(),

    arrivedAt: null,

    traveledM: 0,   // actual distance driven (sum of GPS movement)

    trail: [],      // recorded path of the trip

    lastFix: null,

    arrived: false,

    saved: false

  };

}
 
// ===================================

// 4. SEND DATA TO GOOGLE SHEET

// ===================================

async function saveDistanceToGoogleSheet(distanceKmValue, extra = {}) {

  const sheetStatusEl = document.getElementById("sheetStatus");
 
  if (!GOOGLE_SHEET_WEBAPP_URL || GOOGLE_SHEET_WEBAPP_URL.includes("PASTE_YOUR_WEB_APP_URL")) {

    sheetStatusEl.textContent = "Sheet sync: Web App URL not set.";

    return;

  }

  if (!tripId) {

    sheetStatusEl.textContent = "Sheet sync: Missing tripId in URL.";

    return;

  }

  if (!distanceKmValue) {

    sheetStatusEl.textContent = "Sheet sync: No distance calculated yet.";

    return;

  }
 
  sheetStatusEl.style.color = "#555";

  sheetStatusEl.textContent = "Saving " + distanceKmValue + " Km to Sheet...";
 
  try {

    await fetch(GOOGLE_SHEET_WEBAPP_URL, {

      method: "POST",

      mode: "no-cors",

      headers: { "Content-Type": "text/plain;charset=utf-8" },

      body: JSON.stringify({

        tripId: tripId,

        distanceKm: distanceKmValue,

        ...extra

      })

    });

    sheetStatusEl.textContent = "Saved (" + tripId + "): " + distanceKmValue + " Km";

    sheetStatusEl.style.color = "#188038";

  } catch (err) {

    sheetStatusEl.textContent = "Sheet save failed: " + err.message;

    sheetStatusEl.style.color = "#d93025";

  }

}
 
function tripLogData() {

  return {

    startedAt: new Date(trip.startedAt).toISOString(),

    arrivedAt: trip.arrivedAt ? new Date(trip.arrivedAt).toISOString() : "",

    durationMin: trip.arrivedAt ? Math.round((trip.arrivedAt - trip.startedAt) / 60000) : "",

    traveledKm: (trip.traveledM / 1000).toFixed(2),

    plannedKm: (plannedDistanceM / 1000).toFixed(2)

  };

}
 
window.manualSaveDistance = function () {

  if (latestComputedKm) {

    saveDistanceToGoogleSheet(latestComputedKm);

  }

};
 
// ===================================

// 5. HELPERS

// ===================================

function distanceBetween(a, b) {

  return map.distance(L.latLng(a[0], a[1]), L.latLng(b[0], b[1]));

}
 
function syncRouteLayers() {

  if (plannedRouteLine && map.hasLayer(plannedRouteLine)) {

    plannedRouteLine.bringToBack();

  }

  if (routeLine && map.hasLayer(routeLine)) {

    routeLine.bringToFront();

  }

  if (truckMarker) {

    truckMarker.setZIndexOffset(500);

  }

  if (myLocationMarker && map.hasLayer(myLocationMarker)) {

    myLocationMarker.bringToFront();

  }

}
 
function formatTime(ts) {

  return new Date(ts).toLocaleString("en-PH", {

    month: "short",

    day: "numeric",

    hour: "2-digit",

    minute: "2-digit"

  });

}
 
function formatDuration(ms) {

  const totalMin = Math.round(ms / 60000);

  const h = Math.floor(totalMin / 60);

  const m = totalMin % 60;

  return h > 0 ? h + " h " + m + " min" : m + " min";

}
 
function showTripLog() {

  document.getElementById("logStart").textContent = formatTime(trip.startedAt);

  document.getElementById("logEnd").textContent = formatTime(trip.arrivedAt);

  document.getElementById("logDuration").textContent = formatDuration(trip.arrivedAt - trip.startedAt);

  document.getElementById("logTraveled").textContent = (trip.traveledM / 1000).toFixed(2) + " km";

  document.getElementById("logPlanned").textContent = (plannedDistanceM / 1000).toFixed(2) + " km";

  document.getElementById("tripLog").style.display = "block";

}
 
function hideTripLog() {

  document.getElementById("tripLog").style.display = "none";

}
 
function tripSummaryHtml() {

  return "<b>Trip completed</b><br>" +

    "Duration: " + formatDuration(trip.arrivedAt - trip.startedAt) + "<br>" +

    "Distance travelled: " + (trip.traveledM / 1000).toFixed(2) + " km";

}
 
// Records actual driven distance from consecutive GPS fixes

function recordTravel(lat, lng, accuracy) {

  if (trip.arrived) return;

  if (accuracy !== null && accuracy > 100) return; // skip very poor GPS fixes
 
  const point = [lat, lng];

  if (!trip.lastFix) {

    trip.lastFix = point;

    trip.trail.push(point);

    return;

  }
 
  const step = distanceBetween(trip.lastFix, point);

  if (step < 5) return; // ignore GPS jitter while parked
 
  trip.traveledM += step;

  trip.trail.push(point);

  trip.lastFix = point;

}
 
// ===================================

// 6. LOAD PLANNED ROUTE (OSRM)

// ===================================

async function loadRoute() {

  if (!origin || !destination) {

    document.getElementById("status").textContent =

      "Error: Missing loading or delivery coordinates. Check URL parameters o and d.";

    return;

  }
 
  try {

    document.getElementById("status").textContent = "Calculating road route...";
 
    const url =

      "https://router.project-osrm.org/route/v1/driving/" +

      origin[1] + "," + origin[0] + ";" +

      destination[1] + "," + destination[0] +

      "?overview=full&geometries=geojson";
 
    const response = await fetch(url);

    const data = await response.json();
 
    if (!response.ok || data.code !== "Ok" || !data.routes || !data.routes.length) {

      throw new Error(data.message || "Route unavailable");

    }
 
    routeCoordinates = data.routes[0].geometry.coordinates.map(point => [point[1], point[0]]);

    plannedDistanceM = data.routes[0].distance;

    latestComputedKm = (plannedDistanceM / 1000).toFixed(2);
 
    // Both lines are created but NOT added to the map yet (hidden during the trip)

    plannedRouteLine = L.polyline(routeCoordinates, {

      color: "#4a4a4a",

      weight: 9,

      opacity: 0.65,

      dashArray: "10, 8"

    });
 
    routeLine = L.polyline(routeCoordinates, {

      color: "#1976D2",

      weight: 5,

      opacity: 0.95

    });
 
    loadingMarker = L.marker(origin).addTo(map).bindPopup("Loading Point");

    deliveryMarker = L.marker(destination).addTo(map).bindPopup("Delivery Point");

    truckMarker = L.marker(vehicleStart || origin).addTo(map).bindPopup("Truck / Driver Location");
 
    syncRouteLayers();

    map.fitBounds([origin, destination], { padding: [40, 40] });
 
    // Trip starts now: record the starting point

    const startPoint = vehicleStart || origin;

    recordTravel(startPoint[0], startPoint[1], null);
 
    document.getElementById("status").textContent =

      "Planned route: " + latestComputedKm + " km (route hidden until arrival)";
 
    if (vehicleStart) {

      await updateDriverPosition(vehicleStart[0], vehicleStart[1], null, true);

    } else if (latestGpsPosition) {

      await updateDriverPosition(latestGpsPosition[0], latestGpsPosition[1], null, true);

    }

  } catch (error) {

    document.getElementById("status").textContent = "Error: " + error.message;

  }

}
 
// ===================================

// 7. DRIVER POSITION UPDATES

// ===================================

async function updateDriverPosition(lat, lng, accuracy = null, force = false) {

  if (!destination || !routeLine || trip.arrived) return;
 
  const pos = [Number(lat), Number(lng)];

  if (

    !Number.isFinite(pos[0]) ||

    !Number.isFinite(pos[1]) ||

    Math.abs(pos[0]) > 90 ||

    Math.abs(pos[1]) > 180

  ) return;
 
  if (truckMarker) truckMarker.setLatLng(pos);

  recordTravel(pos[0], pos[1], accuracy);
 
  // Arrived (within 50 m of destination)

  const directMeters = distanceBetween(pos, destination);

  if (directMeters <= 50) {

    await finishTrip();

    return;

  }
 
  // Throttle reroutes

  const now = Date.now();

  if (!force) {

    if (now - lastRerouteTime < 5000) return;

    if (lastRerouteOrigin && distanceBetween(lastRerouteOrigin, pos) < 20) return;

  }

  if (isRerouting) return;
 
  isRerouting = true;

  lastRerouteTime = now;

  lastRerouteOrigin = pos;
 
  try {

    const url =

      "https://router.project-osrm.org/route/v1/driving/" +

      pos[1] + "," + pos[0] + ";" +

      destination[1] + "," + destination[0] +

      "?overview=full&geometries=geojson";
 
    const response = await fetch(url);

    const data = await response.json();
 
    if (!response.ok || data.code !== "Ok" || !data.routes || !data.routes.length) {

      throw new Error(data.message || "Live route unavailable");

    }
 
    const updatedRoute = data.routes[0].geometry.coordinates.map(point => [point[1], point[0]]);

    const remainingKm = (data.routes[0].distance / 1000).toFixed(2);

    latestComputedKm = remainingKm;
 
    // Keep the geometry updated, but the line stays off the map while en route

    routeLine.setLatLngs(updatedRoute);
 
    document.getElementById("status").textContent =

      "En route: " + remainingKm + " km to go | " +

      (trip.traveledM / 1000).toFixed(2) + " km driven";

  } catch (err) {

    console.warn("Live reroute error:", err.message);

  } finally {

    isRerouting = false;

  }

}
 
// ===================================

// 8. ARRIVAL: SHOW ROUTE, TRIP LOG & SAVE

// ===================================

async function finishTrip() {

  if (trip.arrived) return;
 
  // Add the last leg to the destination pin before marking the trip finished

  recordTravel(destination[0], destination[1], null);

  trip.trail.push(destination);
 
  trip.arrived = true;

  trip.arrivedAt = Date.now();
 
  if (truckMarker) truckMarker.setLatLng(destination);
 
  // Show the route line as the path actually driven

  const shownPath = trip.trail.length >= 2 ? trip.trail : routeCoordinates;

  routeLine.setLatLngs(shownPath);

  routeLine.addTo(map);

  routeLine.bindPopup(tripSummaryHtml());
 
  syncRouteLayers();

  map.fitBounds(routeLine.getBounds(), { padding: [40, 40] });

  routeLine.openPopup();
 
  showTripLog();
 
  latestComputedKm = (trip.traveledM / 1000).toFixed(2);

  document.getElementById("status").textContent =

    "Arrived at destination. Driven: " + latestComputedKm + " km";
 
  // Save once automatically on arrival

  if (tripId && !trip.saved) {

    trip.saved = true;

    await saveDistanceToGoogleSheet(latestComputedKm, tripLogData());

  }

}
 
window.setVehiclePosition = function (lat, lng) {

  updateDriverPosition(lat, lng, null, true);

};
 
// ===================================

// 9. LIVE DEVICE GPS TRACKING (BLUE PIN)

// ===================================

function startLiveLocationTracking() {

  const gpsStatusEl = document.getElementById("gpsStatus");
 
  if (!("geolocation" in navigator)) {

    gpsStatusEl.textContent = "GPS not supported on this browser.";

    gpsStatusEl.style.color = "#d93025";

    return;

  }
 
  navigator.geolocation.watchPosition(

    function (pos) {

      const lat = pos.coords.latitude;

      const lng = pos.coords.longitude;

      const accuracy = pos.coords.accuracy;
 
      latestGpsPosition = [lat, lng];
 
      if (!myLocationMarker) {

        accuracyCircle = L.circle([lat, lng], {

          radius: accuracy,

          color: "#1a73e8",

          fillColor: "#1a73e8",

          fillOpacity: 0.12,

          weight: 1

        }).addTo(map);
 
        myLocationMarker = L.circleMarker([lat, lng], {

          radius: 9,

          fillColor: "#1a73e8",

          color: "#ffffff",

          weight: 3,

          opacity: 1,

          fillOpacity: 1

        }).addTo(map).bindPopup("My Live Location");

      } else {

        myLocationMarker.setLatLng([lat, lng]);

        accuracyCircle.setLatLng([lat, lng]);

        accuracyCircle.setRadius(accuracy);

      }
 
      syncRouteLayers();

      gpsStatusEl.textContent = "Live GPS active (±" + Math.round(accuracy) + "m)";

      gpsStatusEl.style.color = "#188038";
 
      if (!vehicleStart && destination) {

        updateDriverPosition(lat, lng, accuracy, false);

      }

    },

    function (err) {

      gpsStatusEl.textContent = "GPS off/denied: " + err.message;

      gpsStatusEl.style.color = "#d93025";

    },

    {

      enableHighAccuracy: true,

      maximumAge: 5000,

      timeout: 15000

    }

  );

}
 
// ===================================

// 10. RESET (START A NEW TRIP)

// ===================================

window.resetRoute = function () {

  if (!routeCoordinates.length) return;
 
  map.removeLayer(routeLine); // hide route again until arrival

  hideTripLog();

  deliveryMarker.closePopup();
 
  trip = newTrip();
 
  routeLine.setLatLngs(routeCoordinates);

  routeLine.setStyle({ color: "#1976D2", weight: 5, opacity: 0.95 });
 
  const startPoint = (!vehicleStart && latestGpsPosition)

    ? latestGpsPosition

    : (vehicleStart || origin);
 
  recordTravel(startPoint[0], startPoint[1], null);

  truckMarker.setLatLng(startPoint);
 
  latestComputedKm = (plannedDistanceM / 1000).toFixed(2);

  map.fitBounds([origin, destination], { padding: [40, 40] });
 
  document.getElementById("status").textContent =

    "Trip reset. Route hidden until arrival.";

  document.getElementById("sheetStatus").textContent =

    "Sheet sync: Waiting for arrival.";

  document.getElementById("sheetStatus").style.color = "#555";
 
  updateDriverPosition(startPoint[0], startPoint[1], null, true);

};
 
// ===================================

// 11. START

// ===================================

loadRoute();

startLiveLocationTracking();
</script>
</body>
</html>
 
