ARISS • CONTACT PRESENTATION DASHBOARD

**User Manual for Event Hosts**

A practical guide for running the ARISS Contact Presentation Dashboard
at school, community and public-contact events worldwide

*Global Edition • Prepared for non-technical hosts and event
coordinators*

| Purpose This manual explains how to prepare, open, configure and operate the ARISS Contact Presentation Dashboard without needing to understand the underlying satellite-tracking software. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**Dashboard provenance acknowledgement: Amateur Radio Experimenters
Group (AREG), Adelaide, South Australia**

Software v1.0.0 \| Manual v1.0 \| August 2026

# 1. Quick Start — Event Day

If you only read one section, use this page. It covers the minimum steps
needed to get the dashboard on screen safely.

| **Important** Prepare and test the dashboard before the audience arrives. Do not make your first connection to the video stream at the scheduled contact time. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|

1\. Place ARISS_Contact_Presentation_Dashboard_v1.0.html in a folder on
the presentation computer.

**2.** Open a Command Prompt, PowerShell or Terminal in that folder.

**3.** Start the small local web server using the command shown below.

| python -m http.server 8080 |
|----------------------------|

4\. Open the dashboard in Chrome or Edge using
http://localhost:8080/ARISS_Contact_Presentation_Dashboard_v1.0.html.

**5.** Open Event Settings and confirm the event name, UTC contact time,
timezone, venue, contact type, RF station and video details.

**6.** Select Save & Apply, then confirm that the map, ISS position and
countdown are updating.

**7.** Test the ARISS video and NASA ISS camera before the session.

**8.** Select Full screen shortly before the audience arrives.

**9.** Keep the event host focused on the programme. If video fails,
leave the ISS map on screen and use the direct YouTube fallback.

### Start command

| python -m http.server 8080 |
|----------------------------|

Then browse to:

| http://localhost:8080/ARISS_Contact_Presentation_Dashboard_v1.0.html |
|----------------------------------------------------------------------|

| **If Python is not recognised** Ask the local IT support person to install Python or to provide another simple local web server. Do not open the dashboard by double-clicking the HTML file if you intend to use embedded YouTube video. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 2. What You Need Before the Event

## 2.1 Equipment

- A Windows, macOS or Linux computer with Chrome or Microsoft Edge.

- A projector, large display or presentation screen.

- Reliable Internet access.

- The ARISS_Contact_Presentation_Dashboard_v1.0.html file.

- Python 3, or another local web-server tool supplied by your IT support
  team.

- The event configuration details supplied by the ARISS/event technical
  team.

- A backup method to play the ARISS stream directly in YouTube.

## 2.2 Information to collect

| Information                        | Example                                                                   |
|------------------------------------|---------------------------------------------------------------------------|
| Event / school / organisation name | Example School ARISS Contact                                              |
| Scheduled contact time in UTC      | 2026-08-14 10:55:37 UTC                                                   |
| Local timezone                     | Australia/Adelaide                                                        |
| Contact type                       | Direct, Telebridge or MultiPoint Telebridge                               |
| Host / venue location              | School or public venue                                                    |
| RF station / telebridge station    | Same as host for direct contacts i.e. may be overseas for telebridge contacts |
| Astronaut / crew member            | As advised by ARISS                                                       |
| ISS amateur-radio callsign         | As advised for the session                                                |
| Downlink frequency                 | As advised by ARISS i.e. commonly displayed for audience context              |
| ARISS video / YouTube stream       | Video ID or URL supplied for the event                                    |

| **UTC matters** Enter the official contact time in UTC when available. The dashboard can then display the correct local time for the host venue. |
|--------------------------------------------------------------------------------------------------------------------------------------------------|

## 2.3 Do a rehearsal

- Open the dashboard on the same computer and network that will be used
  at the event.

- Confirm that the ISS marker moves and the position values update.

- Confirm that the predicted track appears.

- Test both the ARISS stream and NASA ISS camera.

- Check projector resolution and text size from the back of the room.

- Confirm that the computer will not sleep, install updates or show
  notifications during the event.

- Have the direct YouTube link ready in a separate browser tab as a
  fallback.

# 3. Opening and Configuring the Dashboard

## 3.1 Open the dashboard

1\. Open the folder containing
ARISS_Contact_Presentation_Dashboard_v1.0.html.

**2.** Open a terminal or command window in that folder.

**3.** Run: python -m http.server 8080

**4.** Leave that terminal window open for the duration of the event.

**5.** Open Chrome or Edge and browse to the localhost address shown in
the Quick Start section.

| **Do not close the terminal** Closing the terminal stops the local web server. The dashboard page may remain visible for a short time, but reloading or switching functions can fail. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 3.2 Event Settings

Select Event Settings. The settings window contains the information
needed to adapt the same dashboard to a new ARISS contact.

The dashboard is event-neutral by default. AREG is not shown as an
event-support organisation. Its small footer acknowledgement records the
dashboard’s provenance only and may be changed or removed for
distribution by another organisation.

| Setting                           | What it means                                                                                                                                                                                                                                           |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Event title                       | The name shown prominently to the audience.                                                                                                                                                                                                             |
| Subtitle / contact path           | A short description such as “Direct contact” or “Telebridge via IK1SLD, Italy”.                                                                                                                                                                         |
| Contact type                      | Choose Direct, Telebridge, MultiPoint Telebridge or Other.                                                                                                                                                                                              |
| Scheduled contact UTC             | The official scheduled AOS/contact time.                                                                                                                                                                                                                |
| Display timezone                  | The local timezone for the event venue.                                                                                                                                                                                                                 |
| Host name and coordinates         | The school, venue or public event location.                                                                                                                                                                                                             |
| RF station name and coordinates   | The station actually making the radio link to the ISS.                                                                                                                                                                                                  |
| Astronaut / callsign              | Details supplied for the event.                                                                                                                                                                                                                         |
| Frequency                         | Display information for the audience.                                                                                                                                                                                                                   |
| ARISS video                       | The event YouTube video ID or supported stream detail.                                                                                                                                                                                                  |
| NASA video                        | The NASA ISS camera used as an alternative display.                                                                                                                                                                                                     |
| Footer acknowledgement (optional) | A small provenance credit shown at the bottom of the dashboard. The default references AREG as the group associated with the dashboard’s original development i.e. it does not indicate that AREG is supporting the event. It may be changed or left blank. |

## 3.3 Direct versus telebridge contacts

| **Direct contact** The host venue normally communicates with the ISS using its own amateur-radio ground station. The host and RF-station markers may therefore be the same location. |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

| **Telebridge contact** The audience may be in one city or country while a separate ARISS ground station elsewhere provides the radio link to the ISS. The dashboard intentionally shows these as separate locations. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 3.4 Save and export the event

**1.** Select Save & Apply after checking the information.

**2.** Confirm that the title, countdown and locations are correct.

**3.** Select Export event to save a small event configuration file.

**4.** Keep that file with the event run sheet. It can be imported again
if the browser settings are cleared or another computer is used.

## 3.5 About, version and attribution

Select About at any time to confirm the dashboard release, purpose,
provenance, data services and operational limitations. This information
is deliberately kept out of the main audience display so that the event
remains ARISS-focused.

The About panel also explains that the AREG footer credit is a
provenance acknowledgement only. It does not imply that AREG is
participating in the current contact.

# 4. Operating the Dashboard During the Session

## 4.1 What the audience sees

- Current ISS position.

- ISS altitude and orbital speed.

- Predicted ground track.

- Host location and RF ground-station location.

- Countdown to the scheduled contact.

- Live ARISS video or NASA ISS Earth camera.

- Event information, with a small dashboard-provenance acknowledgement
  in the footer.

## 4.2 Recommended sequence

| When                         | Recommended host action                                                                                             |
|------------------------------|---------------------------------------------------------------------------------------------------------------------|
| 15–30 minutes before contact | Show the ISS map, event title and countdown. Confirm video availability privately.                                  |
| 10–15 minutes before contact | Switch to the ARISS event stream when the official stream begins.                                                   |
| During the contact           | Keep ARISS audio as the primary audio. Use the ISS map alongside or behind the contact presentation as appropriate. |
| If the ARISS feed pauses     | Do not panic. Keep the map visible. Use the direct YouTube link if needed.                                          |
| After LOS/contact end        | Switch to the NASA ISS Earth camera or world map and explain where the ISS is continuing on its orbit.              |

## 4.3 Map controls

| Control         | Use it for                                          |
|-----------------|-----------------------------------------------------|
| Host            | Centres the map on the school/event venue.          |
| RF station      | Centres the map on the actual radio ground station. |
| Follow ISS      | Keeps the current ISS position centred as it moves. |
| World           | Shows the broader global orbit context.             |
| Predicted track | Shows the calculated path ahead of the ISS.         |
| Full screen     | Uses the available display area for the audience.   |

## 4.4 Useful keyboard shortcuts

| Key      | Action                |
|----------|-----------------------|
| 1        | ARISS event video     |
| 2        | NASA ISS Earth camera |
| H        | Host view             |
| R (or G) | RF station view       |
| F        | Follow ISS            |
| W        | World view            |
| C        | Event settings        |
| Enter    | Full screen           |

| **Host tip** Avoid repeatedly changing views during the astronaut conversation. The audience should focus on the questions and answers i.e. use the dashboard to support the story, not compete with it. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 5. Troubleshooting — What to Do if Something Goes Wrong

## 5.1 YouTube shows Error 153 or will not play

- Check the browser address. It should begin with http://localhost:8080/
  rather than file:///.

- Confirm that the terminal running python -m http.server 8080 is still
  open.

- Refresh the dashboard once.

- If the embedded player still fails, select the direct YouTube option
  or open the prepared YouTube tab.

- Keep the ISS map visible while changing the video source.

## 5.2 The map shows separate square tiles

- Refresh the current universal dashboard file. The map styling required
  to position the tiles is embedded in the current version.

- If using an older copy, replace it with the current
  ARISS_Contact_Presentation_Dashboard_v1.0.html.

- If the problem persists, perform a hard refresh in Chrome/Edge or open
  an InPrivate/Incognito window.

## 5.3 The ISS position is not updating

- Check that the computer still has Internet access.

- Wait 10–20 seconds. A temporary network interruption should not
  require restarting the event.

- If the position remains stale, refresh the browser page.

- Continue the event using the video or static map if necessary. Do not
  delay the ARISS contact while troubleshooting a display feature.

## 5.3a The orbit status says the fallback elements are old

The dashboard normally downloads current ISS orbital elements from
CelesTrak. If that service is unavailable it can use a built-in fallback
set so the display does not immediately fail.

If the footer warns that fallback elements are more than 14 days old,
treat predicted ground track, AOS/LOS and elevation as potentially
inaccurate. The live ISS position may still be valid because it uses a
separate data source. For a scheduled contact, restore Internet access
or obtain current orbital elements before relying on predictions.

## 5.4 The countdown is wrong

- Open Event Settings.

- Confirm that the contact time was entered in UTC, not local time,
  unless the field explicitly states otherwise.

- Confirm the selected display timezone.

- Select Save & Apply and verify the new countdown.

## 5.5 The host and RF station look wrong

- For a direct contact, both markers may legitimately be at the same or
  nearby location.

- For a telebridge contact, the RF ground station may be hundreds or
  thousands of kilometres from the host venue.

- Check the coordinates supplied by the technical organiser rather than
  moving a marker simply because it looks unexpected.

| **Priority during a live contact** The astronaut contact is more important than the dashboard. If a visual feature fails, use the working map/video/fallback and continue the programme. Troubleshoot after the contact unless the failure prevents the audience hearing the session. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 6. After the Event

**1.** Exit full screen.

**2.** Close the browser when the public session is complete.

**3.** Return to the terminal and press Ctrl+C to stop the local web
server.

**4.** Keep the exported event JSON file with the event records if it
may be useful again.

**5.** Record any problems, stream changes or operational lessons for
the next host.

**6.** Do not reuse an old event configuration without checking the
date, timezone, RF station and video details.

# 7. Host Responsibilities and Good Practice

- Use event information supplied or confirmed by ARISS and the event
  technical team.

- Do not describe a telebridge contact as a direct local RF contact.

- Do not tell the audience that the ISS is above the venue unless the
  live track actually shows that.

- Keep one independent fallback for audio/video playback.

- Avoid changing network, browser or operating-system settings during
  the scheduled contact window.

- Protect the presentation computer from pop-up notifications, personal
  email alerts and automatic sleep.

- The AREG footer acknowledgement records the dashboard’s provenance
  only. It does not mean AREG is supporting, operating or endorsing a
  particular ARISS contact unless that involvement has been separately
  confirmed.

# 8. Plain-English Glossary

| Term                        | Meaning                                                                                                                                                                                     |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AOS - Acquisition of Signal | The point at which the ISS becomes available to the relevant ground station for the contact/pass.                                                                                           |
| LOS - Loss of Signal        | The point at which the radio path to the ISS is lost as the spacecraft moves beyond the station’s usable horizon.                                                                           |
| ARISS                       | Amateur Radio on the International Space Station.                                                                                                                                           |
| ISS                         | International Space Station.                                                                                                                                                                |
| Direct contact              | The school/event site uses its own approved amateur-radio station to communicate with the ISS.                                                                                              |
| Telebridge                  | A separate ARISS ground station provides the radio link to the ISS and connects the audience to that station by another communications path.                                                |
| Ground track                | The path on Earth directly below the ISS as it moves around the planet.                                                                                                                     |
| Predicted track             | A calculated estimate of where the ISS will travel next based on current orbital data.                                                                                                      |
| RF ground station           | The amateur-radio station actually transmitting to and receiving from the ISS.                                                                                                              |
| UTC                         | Coordinated Universal Time - the standard time reference used to schedule international contacts.                                                                                           |
| TLE / orbital elements      | Data used by satellite-tracking software to calculate the predicted orbit. Hosts do not need to edit this manually.                                                                         |
| AREG                        | Amateur Radio Experimenters Group, based in Adelaide, South Australia. Its footer reference is an acknowledgement of dashboard provenance, not an indication of involvement in every event. |

# 9. One-Minute Recovery Plan

| **If the dashboard fails completely** Open the prepared ARISS YouTube stream directly in the browser, make it full screen and continue the event. The dashboard is a presentation aid i.e. it should never become a dependency for the contact itself. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 10. About, Attribution and Distribution

The ARISS Contact Presentation Dashboard v1.0.0 is intended as an
audience-facing presentation aid for ARISS educational contacts. It
supports Direct, Telebridge, MultiPoint Telebridge and other configured
contact arrangements.

The dashboard uses the official ARISS logo. Event-specific details,
including the scheduled contact time, astronaut, callsign, frequency and
radio ground station, should be confirmed by the relevant ARISS contact
coordinator or technical team before presentation.

Primary external services and components:

- ARISS (ariss.org) - programme context and ARISS branding.

- CelesTrak (celestrak.org) - current ISS orbital elements for NORAD
  25544.

- Where The ISS At? (wheretheiss.at) - live ISS position, altitude and
  velocity.

- OpenStreetMap contributors (openstreetmap.org) - map tiles and
  geographic context.

- Leaflet 1.9.4 - interactive map presentation.

- satellite.js 6.0.1 - SGP4 orbit propagation and observer look-angle
  calculations.

- YouTube / NASA / ARISS streams - live video where made available by
  the respective provider.

Privacy and connectivity: event settings are saved in the browser on the
presentation computer and can be exported to a JSON file. The dashboard
does not operate a central configuration service. Internet requests are
made directly to the external map, orbital, position and video services
needed to provide live content.

Operational limitation: this dashboard is not a flight-safety,
mission-control or authoritative radio-link planning system. If any
displayed prediction conflicts with information supplied by ARISS or the
event technical team, use the confirmed ARISS information.

Distribution: the dashboard may be provided to other hosts with the
footer acknowledgement retained, changed or removed as appropriate.
Retaining the AREG acknowledgement records provenance does not
create an operational or support obligation for AREG.

**End of Host User Manual**
