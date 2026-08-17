# ARISS Contact Presentation Dashboard

A reusable, browser-based presentation dashboard for **Amateur Radio on the International Space Station (ARISS)** educational contacts.

The dashboard combines live ISS position, predicted orbital ground track, RF-station look angles and pass information, event countdown/status, and selectable ARISS/NASA video sources in a single presentation view.

> **Operational principle:** this dashboard is a presentation aid. It must never be relied upon as the sole source for an ARISS contact schedule, radio operations, safety decisions, or mission-critical timing.

## Features

- Live ISS position (NORAD 25544)
- SGP4 orbital prediction using current CelesTrak elements where available
- Recent and predicted ground track
- Highlighted predicted track near the configured host location
- Separate host/presentation and RF ground-station locations
- Direct, Telebridge and MultiPoint Telebridge contact support
- RF-station azimuth/elevation and next-pass calculations
- Contact countdown and in-contact/post-contact status
- ARISS event video and NASA ISS Earth-view video switching
- Event settings stored locally in the browser
- Import/export of event configuration JSON
- Embedded critical Leaflet CSS to avoid broken tile-layout failures
- Full-screen presentation controls and keyboard shortcuts
- Built-in fallbacks and operator status information

## Quick start

1. Download or clone this repository.
2. From the repository directory, start a simple local web server:

   ```bash
   python -m http.server 8080
   ```

   On Linux/macOS, `python3 -m http.server 8080` may be required.

3. Open:

   ```text
   http://localhost:8080/
   ```

4. Select **Event settings**, configure the contact, and choose **Save & apply**.
5. Rehearse the dashboard before the event and use **Full screen** when presenting.

Serving the dashboard over HTTP is recommended because embedded video providers such as YouTube may reject playback from a `file://` origin.

## Documentation

- [Host User Manual](docs/HOST-MANUAL.md)
- [Word version of the Host User Manual](docs/ARISS_Contact_Presentation_Dashboard_User_Manual_v1.0.docx)
- [Security and operational notes](SECURITY.md)
- [Contributing](CONTRIBUTING.md)
- [Release history](CHANGELOG.md)

## Event model

The dashboard deliberately separates:

- **Host / presentation location** - the school, organisation or venue where the audience is located.
- **RF ground station** - the amateur-radio station actually providing the RF path to the ISS.

For a **Direct** contact these may be the same location. For a **Telebridge** contact they may be in different countries.

## External services

The dashboard may connect to:

- ARISS - event and programme context
- CelesTrak - ISS orbital elements
- Where The ISS At - live ISS position
- OpenStreetMap - map tiles
- YouTube - ARISS and NASA video embeds
- jsDelivr - `satellite.js`
- unpkg - Leaflet JavaScript

Internet connectivity is therefore required for full functionality. The dashboard includes limited fallback behaviour, but it is not designed as a completely offline orbital-tracking application.

## Privacy

The dashboard does not contain analytics or telemetry code. Event settings are stored in the local browser using `localStorage`. Import/export is performed locally by the browser.

External providers may receive normal web requests when their content or APIs are used; their respective privacy policies apply.

## ARISS logo and third-party material

The ARISS logo included in the dashboard is an official ARISS asset and is **not relicensed by this repository**. ARISS names, marks and associated artwork remain the property of their respective owners. See [NOTICE](NOTICE.md).

OpenStreetMap data is © OpenStreetMap contributors and subject to the Open Database Licence. Other third-party services and libraries retain their respective licences and terms.

## AREG acknowledgement

The default footer acknowledges the **Amateur Radio Experimenters Group (AREG), Adelaide, South Australia** as part of the dashboard's provenance. This acknowledgement does **not** mean AREG is supporting, operating or endorsing a particular ARISS contact unless that involvement has been separately confirmed. The footer acknowledgement can be changed or removed in Event Settings.

## Licence

Original source code and repository documentation are released under the [MIT Licence](LICENSE), excluding third-party logos, trademarks, data, libraries and other material identified in [NOTICE](NOTICE.md).

## Version

Current release: **v1.0.0 - Global Edition — August 2026**
