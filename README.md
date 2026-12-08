# Launch Tracking Coverage Analyzer

Author: Ryan Washington · VT AOE 5984 CesiumJS Midterm

## Project Summary

The Application is a Cesium software to track a simualted rocket Launch 
as it ascends from Launch Complex 39A at Cape Canaveral and evaluate, second by
second, with tracking assets can see the vehicle. The software models 2 grounds
and multiple real satellites integrated through API from CelestTrack. Satellites
are propegates using SGP4 of the current orbital elements. The link 
to each tracking device is shown, from green when the link is close, to yellow when far, and red 
when the link is blocked. An access report page is shown on screen as computes live  
as the software runs. 

Watch a video example of the application here: https://youtu.be/rgujnZiROFw

## Motivation and Goals

Being able to track a rocket during the entirity of its ascent is something that is
critial for any rocket launch. Monitioring helps ensure the rocket is performing 
optimaly, relaying data, and staying on its flight path. Knowing before launch when each
object set to track the launch gains and loses access to the rocket is crucilaly to ensure 
there are no gaps. For actual launch orginizations, like NASA, have complicated
software tools to calcualte access, and ensure a rocket is being tracked. For more 
ameteur work you can use a software like STK, which can be more complicate to use, 
interpret, and share. The purpose of this is to comprimise on the flexibility of something
STK uses in exhcnage fore ease of use. 

## Background and Overview 

**Launch tracking.** As a rocket ascend it needs to be constanly trackded.
Historically this was done by NASA out of Merritt Island (MILA) and Bermuda, which
are the 2 ground station used. Today NASA uses satellites in GEO, while companies
like Space X can track there launchs using there large LEO satellite constellation. These 
will all be used to combination in my application to get full coverage during the launch,
from multiple points. 

**Visibility.** A ground station can track the vehicle only when
the vehicle is above the station's elevation mask. Here a 5 degree limit is used to simulate this mask.
Elevation is computed from the station's geodetic up vector **u** and the unit 
line-of-sight vector **ρ̂** to the rocket: *el* = asin(**u** · **ρ̂**).
For the satellites, a link is open when the straight line
between the rocket and the satellite does not pass through the Earth. For a Geo satellite
this is always connected during the duriation of the simulation. To simualted the 
potetially weaker arrays in a LEO constellation satellite, a 2000km limt was put in for 
the ISS tracking the launch. The strength of the the link(based on distance) also changes the visible
color of the link in the software.

**Orbit data and Propogation** When the application loads it request the orbital elements from
CelesTrak's public API in the OMM json formmat. This format is used to keep up with celestrak's
current API uses. The Sattellite being taken from CelesTrack are the ISS(LEO tracker), and the NASA's
TDRS relay satllite that can see the Cape during the compute lauch window. 

**Reference frames.** The rocket trajectory and ground stations are defined in
the Earth-fixed frame. The LEO orbit is defined as a circular orbit in the TEME
(inertial) frame and rotated into the Earth-fixed frame at each sample time with
`Cesium.Transforms.computeTemeToPseudoFixedMatrix`, the same ECI→ECEF step used
in the earlier course assignments. The GEO satellite is a fixed Earth-fixed
point.

**Launch Window** The Leo satellite used to track the launch is the ISS. To acount for this lauch 
window selection is chosen to be in line with ISS lauch windows. The application scans the next 24 hours 
in 30s long segments to the optimal time to lauch based in norhtboundpasses of the ISS. The liftoff 
is then set 300s before this.

**Ascent model.** The ascent is a simplified kinematic profile along a great
circle at a 45° launch azimuth (typical of a 51.6° ISS-inclination launch). With
*s* = *t*/540 s, altitude is *h* = 210 km·(3*s*² − 2*s*³) and downrange
distance is *d* = 1,400 km·*s*³. This gives a vertical liftoff, a gradual
pitch-over, and horizontal flight at insertion (T+540 s, 210 km, ≈7.8 km/s
ground-relative). 

## Architeture

The script in `midterm.html` has two layers. The mission model is pure math
with no rendering: trajectory functions, visibility tests, and the access-report
loop. The visualization layer turns those functions into Cesium entities,
camera controls, and the overlay. Because both layers call the same functions,
the live links and the access report always agree.

```mermaid
flowchart LR
  subgraph Model["Mission model (pure math)"]
    R["rocketAt(t)<br/>ascent profile"]
    CT["CelesTrak GP API<br/>OMM JSON (2 h cache)"]
    L["satFromOMM()<br/>SGP4 TEME → fixed"]
    W["nextPass()<br/>ISS launch window → T0"]
    CT --> L --> W
    A["ASSETS[]<br/>at(t), ok(p,q)"]
    V["clearLOS / elevationDeg"]
    REP["accessReport()<br/>1 s steps"]
    R --> REP
    A --> REP
    V --> A
    L --> A
  end
  subgraph Viz["Visualization layer"]
    E1["Models: rocket, satellite, ground station"]
    E2["Path entities: ascent, ISS orbit"]
    E3["Polyline entities: links (CallbackProperty)"]
    E4["Label entities"]
    CAM["Camera buttons"]
    UI["Overlay: live readout + report table"]
  end
  R --> E1 & E2 & E3
  A --> E3 & UI
  REP --> UI
  T["Cesium World Terrain + imagery"] --> Viz
```

The requirements are met as follows.

| Requirement | Implementation |
|---|---|
| Three 3D models | `models/rocket.glb`, `models/satellite.glb`, `models/groundstation.glb` |
| Terrain / imagery | Cesium World Terrain (`Cesium.Terrain.fromWorldTerrain()`) with the default ion imagery |
| Camera controls, different method each | Rocket: `viewer.trackedEntity`; ISS: `viewer.flyTo`; TDRS Relay Constelation: `viewer.zoomTo`; MILA: `camera.lookAt`; Bermuda: `camera.setView` |
| Space mission analysis | Ascent access report: AOS, LOS, maximum range, and total coverage |
| Intuitive UI | Scenario sliders for launch azimuth, liftoff time, ground elevation mask, and number of tracking satellites; every change recomputes the trajectory, scene, and access report |
| API integration, time-dynamic data | CelesTrak GP API (OMM JSON) propagated with SGP4 (satellite.js) into `SampledPositionProperty` samples every 20 s |

The rocket uses a `SampledPositionProperty` with Lagrange interpolation and a
`VelocityOrientationProperty`, so the model pitches over as it climbs. Link
polylines use `ArcType.NONE` so they are drawn as straight lines of sight rather
than ground-hugging geodesics.

All scenario settings live in one cfg object (azDeg, t0OffsetMin, maskDeg, nSats).
Moving a slider can move liftoff and the number of tracking satellites. The inturn 
resmaples the rocket and the satillite positions, and the acess report is recomputed.
The "Tracking satellites" adds the ISS first then the TDRS satellites from closet to furthest
distance from the Cape. If a satellite is disbaled by the sliders, its camera is also disabled. 
## Usage

1. Put `midterm.html` and the three models into one Folder
2. Paste your Cesium ion access token into `Cesium.Ion.defaultAccessToken` in
   `midterm.html`.
3. Start a local server in that folder and open the app:
   ```bash
   python3 -m http.server 8000
   # then browse to http://localhost:8000/midterm.html
   ```
4. The clock starts at liftoff at the next ISS pass and runs in realtime(adjustible)
   until T+540 s. Use the Cesium timeline to scrub.
5. Use the overlay buttons to move the camera between the rocket, the ISS, the TDRS Relay
   MILA, and Bermuda. MILA nd Bermuda show the acent from ground view pointed at the rocket
   and following it.
6. Use the slider in the page to change the launch azimuth(30° to 120°), change the liftoff from
   the calculate one 12hrs each way, set the groung elevation mask (0° to 20°), and choose the 
   amount satellites. **Reset Scenerio** restore everything back to when the application was
   first loading. 
6. Read the live block for T+ time, altitude, downrange distance, and each link's
   status and range.
7. Read the Ascent access report table for the quantitative results below.
   The same table is printed with `console.table` in the browser console
   (F12).

To try other scenarios, edit `AZ`, `H`, `D`, `DUR`, the `LEO` object, or the
`ASSETS` array in the mission model section and reload.

## Results

Access report for the baseline scenario (1 s time step, 5° ground elevation
mask, 2,000 km ISS sensor range):

| Asset | AOS (s) | LOS (s) | Time in view (s) | Max range (km) |
|---|---|---|---|---|
| MILA (Merritt Island) | 25 | 501 | 477 | 1,167 |
| Bermuda | 416 | 540 | 125 | 1,074 |
| TDRS East (GEO 41°W) dependent on run
| LEO tracker (550 km) dependent on run

At least one asset sees the vehicle for the entirity of the ascent of the ascent.

These results lead to four findings.

1. As expected the ground stations cannot cover liftoff MILA is about 11 km from the pad,
   so the rocket stays below MILA's 5° mask until T+25 s. With ground stations
   alone, the first 25 s of flight are untracked. TDRS East covers this gap.
2. The MILA-to-Bermuda handover overlaps at around 85 s. Bermuda acquires the
   vehicle at T+416 s (altitude ≈180 km) and MILA loses it at T+501 s (≈205
   km), so ground coverage is continuous from T+25 s to insertion.
3. The GEO relay gives continuous coverage at a range cost. TDRS East sees the
   whole ascent, but its slant range is about 38,000 km, roughly 33 times
   MILA's maximum range. That means far lower received signal strength for the
   same transmitter.
4. The ISS tracking satellite coverage is short. Even on a head-on pass over the pad
   at T+300 s, the LEO tracker is in range for 406 s, and its link is limited by
   the 2,000 km sensor range, not by Earth blockage. This means that any kind of comprehessive
   coverage of a launch by satellites in Leo, would need multiple. This is why cosntallaitons
   have become so common.

## Related Work

- [CesiumJS Fundamentals](https://cesium.com/learn/cesiumjs-fundamentals/) and
  [Creating Entities](https://cesium.com/learn/cesiumjs-learn/cesiumjs-creating-entities/)
  for models, entities, terrain, and camera controls.
- The [Flight Tracker tutorial](https://cesium.com/learn/cesiumjs-learn/cesiumjs-flight-tracker/)
  for `SampledPositionProperty`, `VelocityOrientationProperty`, and path
  visualization.
- Cesium Sandcastle examples (Interpolation, Camera, Polyline) for interpolation
  settings, camera methods, and polyline materials.
- Ansys STK Access reports, which the access table here is modeled on.
- AOE 5984 notes and Homework Pyhton codeson reference frames (TEME/ECI to ECEF}.
- [CelesTrak GP data formats](https://celestrak.org/NORAD/documentation/gp-data-formats.php)
  and [satellite.js](https://github.com/shashwatak/satellite-js) for orbital
  data and SGP4 propagation.


## Conclusion

The cesium application shows that launch tracking coverage depends on a mix
of assets. Ground stations miss liftoff and need overlapping handovers, GEO relay
covers everything but at long range, and a single LEO tracker such as the IIS covers only part
of the ascent. It inlcudeds the intgration of the Celesttrack API and SGP4 
Propogation. A live access report is calculated and shows how different assets give different
importance through a rocket's launch. For next steps: 
-**Link Budgets and Coverage Footprint**: Add in a link budget so the report can give more than 
  just simple visibilty and singal strength based on pure distance. Be able to see the coverage 
  footprint, to make the gaps between diffent object more visible. Adding a way to export this 
  more complex acess report as a csv file as well.
-**More Advnace Launch and Options**: Replace the kinematics style of launch with actual launch trajectories
  from real mission, pulled from csv/CZLM files, or API inegrated as well. WIth this add the ability to 
  change lauch sites, and recalcualte optimal launch window based on these new locations. 
-**Terrian Mask** Add in a terrian mask, rather than using the approxiamted ellipse and terrian slider.
