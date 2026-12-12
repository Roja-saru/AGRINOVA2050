AGRINOVA 2050 mobile web app package

This is a Progressive Web App (PWA) front end. It is not an APK.
Deploy the contents of this folder to an HTTPS static web host, then open its URL in Chrome on Android and choose Add to Home screen / Install app.

The app expects the ESP32 firmware to provide:
GET /api/status
GET /api/pump?state=on|off
GET /api/mode?value=auto|manual

The phone and ESP32 must be on the same local network/hotspot. The current ESP32 sketch supplied earlier provides these endpoints and adds Access-Control-Allow-Origin for JSON responses. It must be flashed to the ESP32 and configured with the phone hotspot credentials first.

Safety: verify relay 3.3V logic compatibility and sensor voltage before wiring. Calibrate soil sensor readings. Do not run pump dry; keep electronics away from water.
