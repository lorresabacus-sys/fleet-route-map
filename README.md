const SHEET_CONFIG = {
  TRIPS: 'Trips',
  LOADING_POINTS: 'Loading Points',
  DELIVERY_POINTS: 'Delivery Points',
  TRACKER_BASE_URL: 'https://lorresabacus-sys.github.io/Index.html/Index.html',

  HEADERS: {
    TRIP_ID: 'Trip ID',
    LOADING_NAME: 'Loading Point',
    DELIVERY_NAME: 'Delivery Point',
    LOADING_COORD: 'Loading Coordinates',
    DELIVERY_COORD: 'Delivery Coordinates',
    ROUTE_LINK: 'Route Link',
    ROUTE_IMG: 'Route Map Image',
    TOTAL_DISTANCE: 'Total Distance Travelled (KM)',
    DRIVER_ID: 'Driver Identifier Number'
  }
};

const TRACCAR_CONFIG = {
  BASE_URL: 'https://YOUR-TRACCAR-SERVER-URL', // ilisi sa imong tinuod nga Traccar URL
  API_TOKEN: 'YOUR_TRACCAR_API_TOKEN',        // ilisi sa imong API token (o gamita ang EMAIL/PASSWORD sa ubos)
  EMAIL: '',
  PASSWORD: ''
};


/************************************************************
- 1. UPDATE ALL TRIP ROUTES
 ************************************************************/

function updateAllTripRoutes() {

  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const tripsSheet = ss.getSheetByName(SHEET_CONFIG.TRIPS);

  if (!tripsSheet) return;

  const data = tripsSheet.getDataRange().getValues();

  if (data.length < 2) return;

  const cols = getColumnIndexes_(data[0]);

  const lpMap = buildLocationLookup_(
    ss.getSheetByName(SHEET_CONFIG.LOADING_POINTS), 3, 4
  );

  const dpMap = buildLocationLookup_(
    ss.getSheetByName(SHEET_CONFIG.DELIVERY_POINTS), 2, 3
  );

  for (let i = 1; i < data.length; i++) {

    processTripRow_(
      tripsSheet,
      i + 1,
      data[i],
      cols,
      lpMap,
      dpMap,
      true
    );

  }

}


/************************************************************
- 2. IMPROVED AUTOMATIC ON EDIT
- Supports multiple edited rows.
 ************************************************************/

function onEdit(e) {

  if (!e || !e.range) return;

  const sheet = e.range.getSheet();

  if (sheet.getName() !== SHEET_CONFIG.TRIPS) return;

  const startRow = Math.max(2, e.range.getRow());
  const endRow = e.range.getLastRow();

  if (startRow > endRow) return;

  const ss = e.source;
  const lastCol = sheet.getLastColumn();

  const headers = sheet
    .getRange(1, 1, 1, lastCol)
    .getValues()[0];

  const cols = getColumnIndexes_(headers);

  const lpMap = buildLocationLookup_(
    ss.getSheetByName(SHEET_CONFIG.LOADING_POINTS), 3, 4
  );

  const dpMap = buildLocationLookup_(
    ss.getSheetByName(SHEET_CONFIG.DELIVERY_POINTS), 2, 3
  );

  for (let row = startRow; row <= endRow; row++) {

    const rowValues = sheet
      .getRange(row, 1, 1, lastCol)
      .getValues()[0];

    processTripRow_(
      sheet,
      row,
      rowValues,
      cols,
      lpMap,
      dpMap,
      true
    );

  }

}


/************************************************************
- 3. PROCESS INDIVIDUAL TRIP
 ************************************************************/

function processTripRow_(
  sheet,
  rowNum,
  rowValues,
  cols,
  lpMap,
  dpMap,
  forceUpdate = false
) {

  const H = SHEET_CONFIG.HEADERS;

  const tripId = cols[H.TRIP_ID]
    ? String(rowValues[cols[H.TRIP_ID] - 1]).trim()
    : '';

  let startCoord = cols[H.LOADING_COORD]
    ? String(rowValues[cols[H.LOADING_COORD] - 1]).trim()
    : '';

  let endCoord = cols[H.DELIVERY_COORD]
    ? String(rowValues[cols[H.DELIVERY_COORD] - 1]).trim()
    : '';

  // Get Loading Coordinates

  if (!startCoord && cols[H.LOADING_NAME]) {

    const lpName = String(
      rowValues[cols[H.LOADING_NAME] - 1]
    ).trim();

    startCoord = lpMap[lpName] || '';

  }

  // Get Delivery Coordinates

  if (!endCoord && cols[H.DELIVERY_NAME]) {

    const dpName = String(
      rowValues[cols[H.DELIVERY_NAME] - 1]
    ).trim();

    endCoord = dpMap[dpName] || '';

  }

  if (!startCoord || !endCoord) return;

  // Fleet Route Tracker Link (with tripId, o, d)

  if (cols[H.ROUTE_LINK]) {

    const existingLink = rowValues[
      cols[H.ROUTE_LINK] - 1
    ];

    if (forceUpdate || !existingLink) {

      const trackerUrl = generateFleetTrackerUrl_(
        tripId,
        startCoord,
        endCoord
      );

      sheet.getRange(
        rowNum,
        cols[H.ROUTE_LINK]
      ).setValue(trackerUrl);

    }

  }

  // OSRM Route Map Image

  if (cols[H.ROUTE_IMG]) {

    const existingImg = rowValues[
      cols[H.ROUTE_IMG] - 1
    ];

    if (forceUpdate || !existingImg) {

      const mapImgUrl = generateOSRMStaticMapUrl_(
        startCoord,
        endCoord
      );

      if (mapImgUrl) {

        sheet.getRange(
          rowNum,
          cols[H.ROUTE_IMG]
        ).setValue(mapImgUrl);

      }

    }

  }

}


/************************************************************
- 4. GET COLUMN INDEXES
 ************************************************************/

function getColumnIndexes_(headers) {

  const cleanHeaders = headers.map(
    h => String(h).replace(/\s+/g, ' ').trim()
  );

  const indexes = {};

  Object.values(SHEET_CONFIG.HEADERS).forEach(name => {

    const idx = cleanHeaders.indexOf(name);

    if (idx !== -1) {
      indexes[name] = idx + 1;
    }

  });

  return indexes;

}


/************************************************************
- 5. BUILD LOADING / DELIVERY LOOKUP
 ************************************************************/

function buildLocationLookup_(sheet, nameCol, latLngCol) {

  const map = {};

  if (!sheet) return map;

  const rows = sheet.getDataRange().getValues();

  for (let i = 1; i < rows.length; i++) {

    const name = String(
      rows[i][nameCol - 1]
    ).trim();

    const coord = String(
      rows[i][latLngCol - 1]
    ).trim();

    if (name && coord) {

      map[name] = coord;

    }

  }

  return map;

}


/************************************************************
- 6. FLEET ROUTE TRACKER URL (GITHUB PAGES MAP)
 ************************************************************/

function generateFleetTrackerUrl_(
  tripId,
  startLatLng,
  endLatLng
) {

  const origin = encodeURIComponent(startLatLng);
  const dest = encodeURIComponent(endLatLng);
  const idParam = tripId ? `tripId=${encodeURIComponent(tripId)}&` : '';

  return `${SHEET_CONFIG.TRACKER_BASE_URL}?${idParam}o=${origin}&d=${dest}`;

}


/************************************************************
- 7. OSRM STATIC ROUTE MAP IMAGE
 ************************************************************/

function generateOSRMStaticMapUrl_(
  startLatLng,
  endLatLng
) {

  try {

    const [lat1, lon1] = startLatLng
      .split(',')
      .map(s => s.trim());

    const [lat2, lon2] = endLatLng
      .split(',')
      .map(s => s.trim());

    if (
      !lat1 || !lon1 ||
      !lat2 || !lon2
    ) return '';

    const osrmUrl =
      `https://router.project-osrm.org/route/v1/driving/` +
      `${lon1},${lat1};${lon2},${lat2}` +
      `?overview=full&geometries=polyline`;

    const response = UrlFetchApp.fetch(
      osrmUrl,
      { muteHttpExceptions: true }
    );

    if (response.getResponseCode() !== 200) {
      return '';
    }

    const json = JSON.parse(
      response.getContentText()
    );

    if (
      json.code !== 'Ok' ||
      !json.routes ||
      !json.routes.length
    ) return '';

    const encodedPolyline = encodeURIComponent(
      json.routes[0].geometry
    );

    return (
      `https://staticmap.openstreetmap.de/staticmap.php` +
      `?size=600x400&maptype=mapnik` +
      `&markers=${lat1},${lon1},ol-marker-green|${lat2},${lon2},ol-marker` +
      `&path=weight:5|color:0x0066ffff|enc:${encodedPolyline}`
    );

  } catch (err) {

    Logger.log('OSRM Error: ' + err.toString());

    return '';

  }

}


/************************************************************
- 8. DRIVING DISTANCE CALCULATOR
 ************************************************************/

function DRIVING_DISTANCE_KM(origin, destination) {

  if (!origin || !destination) return '';

  try {

    const directions = Maps.newDirectionFinder()
      .setOrigin(origin.toString().trim())
      .setDestination(destination.toString().trim())
      .setMode(Maps.DirectionFinder.Mode.DRIVING)
      .getDirections();

    if (
      directions.routes &&
      directions.routes.length > 0
    ) {

      const meters =
        directions.routes[0].legs[0].distance.value;

      return Math.round(
        (meters / 1000) * 100
      ) / 100;

    }

    return 'Route not found';

  } catch (err) {

    Logger.log('Distance Error: ' + err.toString());

    return 'Error';

  }

}


/************************************************************
- 9. WEB APP ENDPOINT: SAVE LIVE GPS DISTANCE FROM MAP
 ************************************************************/

function doPost(e) {

  try {

    if (!e || !e.postData || !e.postData.contents) {
      return jsonResponse_({ status: 'error', message: 'Empty payload' });
    }

    const payload = JSON.parse(e.postData.contents);
    const tripId = String(payload.tripId || '').trim();
    const distanceKm = String(payload.distanceKm || '').trim();

    if (!tripId || !distanceKm) {
      return jsonResponse_({ status: 'error', message: 'Missing tripId or distanceKm' });
    }

    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const tripsSheet = ss.getSheetByName(SHEET_CONFIG.TRIPS) || ss.getSheets()[0];
    const data = tripsSheet.getDataRange().getValues();

    if (data.length < 2) {
      return jsonResponse_({ status: 'error', message: 'No trip rows found' });
    }

    const cols = getColumnIndexes_(data[0]);
    const tripIdCol = cols[SHEET_CONFIG.HEADERS.TRIP_ID];
    const distCol = cols[SHEET_CONFIG.HEADERS.TOTAL_DISTANCE];

    if (!tripIdCol || !distCol) {
      return jsonResponse_({
        status: 'error',
        message: 'Trip ID or Total Distance Travelled (KM) column not found'
      });
    }

    for (let i = 1; i < data.length; i++) {
      const rowTripId = String(data[i][tripIdCol - 1]).trim();
      if (rowTripId === tripId) {
        tripsSheet.getRange(i + 1, distCol).setValue(distanceKm + ' Km');
        return jsonResponse_({
          status: 'success',
          tripId: tripId,
          row: i + 1,
          distance: distanceKm + ' Km'
        });
      }
    }

    return jsonResponse_({
      status: 'error',
      message: 'Trip ID not found: ' + tripId
    });

  } catch (err) {
    return jsonResponse_({ status: 'error', message: err.toString() });
  }

}


/************************************************************
- 10. TRACCAR GPS TO DESTINATION -> TOTAL DISTANCE TRAVELLED
 ************************************************************/

function updateTotalDistanceFromTraccar() {

  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const tripsSheet = ss.getSheetByName(SHEET_CONFIG.TRIPS);

  if (!tripsSheet) return;

  const data = tripsSheet.getDataRange().getValues();
  if (data.length < 2) return;

  const H = SHEET_CONFIG.HEADERS;
  const cols = getColumnIndexes_(data[0]);

  const destCol = cols[H.DELIVERY_COORD];
  const distCol = cols[H.TOTAL_DISTANCE];
  const driverIdCol = cols[H.DRIVER_ID];

  if (!destCol || !distCol || !driverIdCol) {
    Logger.log('Missing Delivery Coordinates, Total Distance Travelled (KM), or Driver Identifier Number column');
    return;
  }

  const positionsByUniqueId = getTraccarLatestPositionsMap_();

  for (let i = 1; i < data.length; i++) {

    const rowNum = i + 1;
    const driverIdent = String(data[i][driverIdCol - 1] || '').trim();
    const destCoord = String(data[i][destCol - 1] || '').trim();
    const existingDist = String(data[i][distCol - 1] || '').trim();

    if (!driverIdent || !destCoord || existingDist) continue;

    const gpsPos = positionsByUniqueId[driverIdent];
    if (!gpsPos) continue;

    const km = getOsrmDrivingKm_(`${gpsPos.lat},${gpsPos.lng}`, destCoord);

    if (km !== null) {
      tripsSheet.getRange(rowNum, distCol).setValue(km + ' Km');
    }

  }

}

function getTraccarLatestPositionsMap_() {

  const map = {};
  const baseUrl = String(TRACCAR_CONFIG.BASE_URL || '').replace(/\/+$/, '');

  if (!baseUrl || baseUrl.includes('YOUR-TRACCAR-SERVER-URL')) {
    return map;
  }

  const options = {
    method: 'get',
    muteHttpExceptions: true,
    headers: {
      'Accept': 'application/json'
    }
  };

  if (TRACCAR_CONFIG.API_TOKEN && !TRACCAR_CONFIG.API_TOKEN.includes('YOUR_TRACCAR_API_TOKEN')) {
    options.headers['Authorization'] = 'Bearer ' + TRACCAR_CONFIG.API_TOKEN;
  } else if (TRACCAR_CONFIG.EMAIL && TRACCAR_CONFIG.PASSWORD) {
    options.headers['Authorization'] = 'Basic ' + Utilities.base64Encode(
      TRACCAR_CONFIG.EMAIL + ':' + TRACCAR_CONFIG.PASSWORD
    );
  }

  const devRes = UrlFetchApp.fetch(`${baseUrl}/api/devices`, options);
  if (devRes.getResponseCode() !== 200) {
    Logger.log('Traccar devices error: ' + devRes.getContentText());
    return map;
  }

  const devices = JSON.parse(devRes.getContentText());
  const idToUniqueId = {};

  devices.forEach(d => {
    if (d.id && d.uniqueId) {
      idToUniqueId[String(d.id)] = String(d.uniqueId).trim();
    }
  });

  const posRes = UrlFetchApp.fetch(`${baseUrl}/api/positions`, options);
  if (posRes.getResponseCode() !== 200) {
    Logger.log('Traccar positions error: ' + posRes.getContentText());
    return map;
  }

  const positions = JSON.parse(posRes.getContentText());

  positions.forEach(p => {
    const uniqueId = idToUniqueId[String(p.deviceId)];
    if (uniqueId && typeof p.latitude === 'number' && typeof p.longitude === 'number') {
      map[uniqueId] = {
        lat: p.latitude,
        lng: p.longitude
      };
    }
  });

  return map;

}

function getOsrmDrivingKm_(originLatLng, destLatLng) {

  try {

    const [lat1, lon1] = originLatLng.split(',').map(s => Number(s.trim()));
    const [lat2, lon2] = destLatLng.split(',').map(s => Number(s.trim()));

    if (
      !Number.isFinite(lat1) || !Number.isFinite(lon1) ||
      !Number.isFinite(lat2) || !Number.isFinite(lon2)
    ) return null;

    const url =
      `https://router.project-osrm.org/route/v1/driving/` +
      `${lon1},${lat1};${lon2},${lat2}?overview=false`;

    const res = UrlFetchApp.fetch(url, { muteHttpExceptions: true });
    if (res.getResponseCode() !== 200) return null;

    const json = JSON.parse(res.getContentText());
    if (json.code !== 'Ok' || !json.routes || !json.routes.length) return null;

    return (json.routes[0].distance / 1000).toFixed(2);

  } catch (err) {

    Logger.log('OSRM error: ' + err.toString());
    return null;

  }

}

function jsonResponse_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
