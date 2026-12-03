<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fleet Route Tracker</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>
html,body,#map{height:100%;width:100%;margin:0;font-family:Arial,sans-serif}
#panel{position:absolute;top:12px;left:12px;z-index:1000;background:#fff;padding:14px;border-radius:9px;width:270px;max-width:calc(100vw - 52px);box-shadow:0 2px 10px #0003;box-sizing:border-box}
#panel b{font-size:17px}
#status,#gpsStatus,#sheetStatus{margin-top:8px;font-size:13px;line-height:1.4;overflow-wrap:anywhere}
#gpsStatus{font-size:12px;color:#1a73e8}
#sheetStatus{font-size:11px;color:#555}
.btn-row{display:flex;gap:8px;margin-top:10px}
button{padding:8px 12px;border:0;border-radius:5px;background:#1976d2;color:#fff;cursor:pointer;font-size:12px}
#resetBtn{background:#666}
#tripLog{display:none;margin-top:10px;padding:10px;border-radius:6px;background:#f1f8f4;border:1px solid #188038;font-size:12px;line-height:1.5}
#tripLog h4{margin:0 0 6px;font-size:14px;color:#188038}
#tripLog table{width:100%;border-collapse:collapse}
#tripLog td{padding:2px 0}
#tripLog td:last-child{text-align:right;font-weight:bold}
.legend{font-size:11px;color:#555;margin-top:8px}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin:0 4px 0 8px}
@media(max-width:600px){#panel{top:8px;left:8px;padding:10px;width:235px}}
</style>
</head>
<body>

<div id="panel">
  <b>Fleet Route Tracker</b>
  <div id="status">Loading route...</div>
  <div id="gpsStatus">Waiting for Traccar GPS...</div>
  <div id="sheetStatus">Sheet sync: waiting</div>

  <div class="legend">
    <span class="dot" style="background:#1976d2"></span>Road route
    <span class="dot" style="background:#16a34a"></span>Actual GPS path
  </div>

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
    <button onclick="manualSaveDistance()">Save KM</button>
    <button onclick="resetRoute()" id="resetBtn">Reset</button>
  </div>
</div>

<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
// ================= CONFIGURATION =================

// YOUR NEW TRACCAR GPS APPS SCRIPT URL
const GPS_API_URL =
"https://script.google.com/macros/s/AKfycbyL8xjlHQm-Jx_d9FY9SMA9A0Vf4EE5zIw1ZuH6Gl_Ye9GjL-v7u0JrUdNRKkU8nF7GWw/exec";

// EXISTING GOOGLE SHEETS WEB APP URL
const GOOGLE_SHEET_WEBAPP_URL =
"https://script.google.com/macros/s/AKfycbzi8HebLj59GpkORG4jvFlMGC91RWJ5c5NluDamK7CMgZ5tmGrONC5y2Ngbz3K5df0UNA/exec";

const GPS_POLL_MS = 10000;
const ARRIVAL_RADIUS_METERS = 50;
const MIN_STEP_METERS = 5;
const MAX_STEP_METERS = 2000;


// ================= URL PARAMETERS =================

const params = new URLSearchParams(window.location.search);

const tripId = params.get("tripId") || "";
const deviceId = params.get("deviceId") || "";

function getCoordinate(value){
  if(!value) return null;

  const parts = value.split(",").map(v => Number(v.trim()));

  if(
    parts.length !== 2 ||
    !parts.every(Number.isFinite) ||
    Math.abs(parts[0]) > 90 ||
    Math.abs(parts[1]) > 180
  ) return null;

  return [parts[0],parts[1]];
}

const origin = getCoordinate(params.get("o"));
const destination = getCoordinate(params.get("d"));
const vehicleStart = getCoordinate(params.get("v"));


// ================= MAP =================

const map = L.map("map").setView([10.3157,123.8854],12);

L.tileLayer(
  "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
  {
    maxZoom:19,
    attribution:"&copy; OpenStreetMap contributors"
  }
).addTo(map);

const $ = id => document.getElementById(id);

function status(t){
  $("status").textContent = t;
}

function gpsStatus(t,color){
  $("gpsStatus").textContent = t;
  $("gpsStatus").style.color = color || "#1a73e8";
}

function sheetStatus(t,color){
  $("sheetStatus").textContent = t;
  $("sheetStatus").style.color = color || "#555";
}

function distanceBetween(a,b){
  return map.distance(
    L.latLng(a[0],a[1]),
    L.latLng(b[0],b[1])
  );
}

function formatTime(ts){
  return new Date(ts).toLocaleString("en-PH",{
    month:"short",
    day:"numeric",
    hour:"2-digit",
    minute:"2-digit"
  });
}

function formatDuration(ms){
  const m = Math.max(0,Math.round(ms/60000));
  const h = Math.floor(m/60);
  return h ? h+" h "+(m%60)+" min" : m+" min";
}


// ================= TRIP STATE =================

let routeCoordinates = [];
let plannedDistanceM = 0;

let roadRouteLine = null;
let actualPathLine = null;

let truckMarker = null;
let loadingMarker = null;
let deliveryMarker = null;

let actualPath = [];
let lastAcceptedFix = null;

let traveledM = 0;
let startedAt = Date.now();
let arrivedAt = null;
let arrived = false;
let saving = false;

let pollTimer = null;
let rerouting = false;
let lastRerouteAt = 0;
let lastReroutePoint = null;
let gpsRequestPending = false;


// ================= ROAD ROUTING =================

async function getRoadRoute(start,end){

  const url =
    "https://router.project-osrm.org/route/v1/driving/" +
    start[1]+","+start[0]+";"+
    end[1]+","+end[0]+
    "?overview=full&geometries=geojson";

  const response = await fetch(url);

  if(!response.ok){
    throw new Error("Routing service HTTP "+response.status);
  }

  const data = await response.json();

  if(data.code !== "Ok" || !data.routes || !data.routes.length){
    throw new Error(data.message || "Road route unavailable");
  }

  return {
    points:data.routes[0].geometry.coordinates.map(
      p => [p[1],p[0]]
    ),
    distance:data.routes[0].distance
  };
}


// ================= LOAD ROUTE =================

async function loadRoute(){

  if(!origin || !destination){
    status("Missing coordinates. URL needs o=loadingLat,loadingLng and d=deliveryLat,deliveryLng.");
    return;
  }

  try{

    status("Calculating loading-to-delivery road route...");

    const route = await getRoadRoute(origin,destination);

    routeCoordinates = route.points;
    plannedDistanceM = route.distance;

    roadRouteLine = L.polyline(
      routeCoordinates,
      {
        color:"#1976d2",
        weight:6,
        opacity:.9
      }
    ).addTo(map);

    actualPathLine = L.polyline(
      [],
      {
        color:"#16a34a",
        weight:5,
        opacity:.95
      }
    ).addTo(map);

    loadingMarker = L.marker(origin)
      .addTo(map)
      .bindPopup("Loading Point");

    deliveryMarker = L.marker(destination)
      .addTo(map)
      .bindPopup("Delivery Point");

    const start = vehicleStart || origin;

    truckMarker = L.marker(start)
      .addTo(map)
      .bindPopup("Traccar Driver Location");

    map.fitBounds(
      L.latLngBounds([origin,destination]),
      {padding:[40,40]}
    );

    status(
      "Planned road distance: "+
      (plannedDistanceM/1000).toFixed(2)+
      " km. Waiting for Traccar."
    );

    if(vehicleStart){
      acceptPosition(
        vehicleStart[0],
        vehicleStart[1],
        null,
        new Date().toISOString()
      );
    }

  }catch(err){
    status("Route error: "+err.message);
  }
}


// ================= ACTUAL GPS TRACK =================

function acceptPosition(lat,lng,speed,fixTime){

  if(arrived || !truckMarker) return;

  const point = [Number(lat),Number(lng)];

  if(
    !point.every(Number.isFinite) ||
    Math.abs(point[0]) > 90 ||
    Math.abs(point[1]) > 180
  ) return;

  truckMarker.setLatLng(point);

  truckMarker.setPopupContent(
    "Traccar Driver Location<br>Speed: "+
    (speed == null ? "N/A" :
    (Number(speed)*1.852).toFixed(1)+" km/h")
  );

  if(!lastAcceptedFix){

    lastAcceptedFix = point;
    actualPath.push(point);

  }else{

    const step = distanceBetween(lastAcceptedFix,point);

    if(step >= MIN_STEP_METERS && step <= MAX_STEP_METERS){

      traveledM += step;
      actualPath.push(point);
      lastAcceptedFix = point;

    }
  }

  actualPathLine.setLatLngs(actualPath);

  const fixDate = fixTime ? new Date(fixTime) : new Date();

  const age = Math.max(
    0,
    Math.round((Date.now()-fixDate.getTime())/1000)
  );

  gpsStatus(
    "Traccar GPS active · fix "+age+
    " seconds old · speed "+
    (speed == null ? "N/A" :
    (Number(speed)*1.852).toFixed(1)+" km/h"),
    age > 120 ? "#d97706" : "#188038"
  );

  const toDestination = distanceBetween(point,destination);

  status(
    "En route · "+
    (traveledM/1000).toFixed(2)+
    " km travelled · "+
    (toDestination/1000).toFixed(2)+
    " km direct to destination"
  );

  if(toDestination <= ARRIVAL_RADIUS_METERS){
    finishTrip();
    return;
  }

  refreshRoadRoute(point);
}


// ================= LIVE ROAD REROUTING =================

async function refreshRoadRoute(point){

  const now = Date.now();

  if(rerouting || now-lastRerouteAt < 10000) return;

  if(
    lastReroutePoint &&
    distanceBetween(lastReroutePoint,point) < 40
  ) return;

  rerouting = true;
  lastRerouteAt = now;
  lastReroutePoint = point;

  try{

    const route = await getRoadRoute(point,destination);

    roadRouteLine.setLatLngs(route.points);
    roadRouteLine.bringToBack();

    actualPathLine.bringToFront();
    truckMarker.setZIndexOffset(1000);

  }catch(err){
    console.warn("Live road reroute failed:",err.message);
  }

  finally{
    rerouting = false;
  }
}


// ================= TRACCAR GPS CONNECTION =================

window.fleetTraccarCallback = function(data){

  gpsRequestPending = false;

  if(!data || !data.success){
    gpsStatus(
      "Traccar: "+
      (data && data.error ? data.error : "Invalid response"),
      "#d93025"
    );
    return;
  }

  const p = data.position;

  if(!p || p.latitude == null || p.longitude == null){
    gpsStatus("No latest position available for this device.","#d93025");
    return;
  }

  acceptPosition(
    p.latitude,
    p.longitude,
    p.speed,
    p.fixTime || p.deviceTime
  );
};


function pollTraccar(){

  if(arrived || gpsRequestPending) return;

  if(!deviceId){
    gpsStatus("Missing deviceId in page URL.","#d93025");
    return;
  }

  if(!GPS_API_URL){
    gpsStatus("Set your Traccar GPS Apps Script URL.","#d93025");
    return;
  }

  gpsRequestPending = true;

  const sep = GPS_API_URL.includes("?") ? "&" : "?";

  const script = document.createElement("script");

  script.src =
    GPS_API_URL+
    sep+
    "deviceId="+encodeURIComponent(deviceId)+
    "&callback=fleetTraccarCallback&_="+Date.now();

  script.async = true;

  script.onerror = function(){
    gpsRequestPending = false;
    script.remove();

    gpsStatus(
      "Cannot reach GPS Apps Script. Check deployment URL/access.",
      "#d93025"
    );
  };

  script.onload = function(){
    script.remove();
  };

  document.head.appendChild(script);
}


// ================= GOOGLE SHEETS SAVE =================

async function saveDistanceToGoogleSheet(distanceKm,extra={}){

  if(!tripId){
    sheetStatus("Sheet sync: missing tripId in URL.","#d93025");
    return;
  }

  if(!distanceKm || !Number.isFinite(Number(distanceKm))){
    sheetStatus("Sheet sync: no distance calculated.","#d97706");
    return;
  }

  if(saving) return;

  saving = true;

  sheetStatus("Sending trip data to Google Sheets...");

  try{

    await fetch(GOOGLE_SHEET_WEBAPP_URL,{
      method:"POST",
      mode:"no-cors",
      headers:{
        "Content-Type":"text/plain;charset=utf-8"
      },
      body:JSON.stringify({
        tripId:tripId,
        distanceKm:Number(distanceKm),
        ...extra
      })
    });

    sheetStatus(
      "Save request sent. Verify trip "+
      tripId+" in Google Sheets.",
      "#188038"
    );

  }catch(err){

    sheetStatus("Sheet save failed: "+err.message,"#d93025");

  }finally{
    saving = false;
  }
}


function tripLogData(){

  return {
    startedAt:new Date(startedAt).toISOString(),

    arrivedAt:arrivedAt ?
      new Date(arrivedAt).toISOString() : "",

    durationMin:arrivedAt ?
      Math.round((arrivedAt-startedAt)/60000) : "",

    traveledKm:(traveledM/1000).toFixed(2),

    plannedKm:(plannedDistanceM/1000).toFixed(2)
  };
}


function showTripLog(){

  $("logStart").textContent = formatTime(startedAt);
  $("logEnd").textContent = formatTime(arrivedAt);

  $("logDuration").textContent =
    formatDuration(arrivedAt-startedAt);

  $("logTraveled").textContent =
    (traveledM/1000).toFixed(2)+" km";

  $("logPlanned").textContent =
    (plannedDistanceM/1000).toFixed(2)+" km";

  $("tripLog").style.display = "block";
}


// ================= ARRIVAL =================

async function finishTrip(){

  if(arrived) return;

  arrived = true;
  arrivedAt = Date.now();

  if(pollTimer) clearInterval(pollTimer);

  showTripLog();

  status(
    "Arrived at Delivery Point. Actual GPS distance: "+
    (traveledM/1000).toFixed(2)+" km."
  );

  if(tripId){
    await saveDistanceToGoogleSheet(
      (traveledM/1000).toFixed(2),
      tripLogData()
    );
  }
}


window.manualSaveDistance = function(){

  saveDistanceToGoogleSheet(
    (traveledM/1000).toFixed(2),
    tripLogData()
  );
};


// ================= RESET =================

window.resetRoute = function(){

  if(!routeCoordinates.length || !truckMarker) return;

  if(pollTimer) clearInterval(pollTimer);

  arrived = false;
  arrivedAt = null;
  traveledM = 0;
  actualPath = [];

  lastAcceptedFix = null;
  lastReroutePoint = null;
  lastRerouteAt = 0;

  startedAt = Date.now();

  actualPathLine.setLatLngs([]);
  roadRouteLine.setLatLngs(routeCoordinates);

  $("tripLog").style.display = "none";

  const start = truckMarker.getLatLng();
  const point = [start.lat,start.lng];

  lastAcceptedFix = point;
  actualPath = [point];

  status("Tracking reset. Waiting for the next Traccar GPS update.");

  sheetStatus(
    "Sheet sync: waiting. No previous records were deleted."
  );

  pollTraccar();

  pollTimer = setInterval(pollTraccar,GPS_POLL_MS);
};


// ================= START TRACKER =================

async function start(){

  await loadRoute();

  if(!routeCoordinates.length) return;

  if(!deviceId){

    gpsStatus(
      "Add &deviceId=YOUR_TRACCAR_DEVICE_ID to the URL.",
      "#d97706"
    );

  }else{

    pollTraccar();

    pollTimer = setInterval(
      pollTraccar,
      GPS_POLL_MS
    );

  }
}

start();

</script>
</body>
</html>
