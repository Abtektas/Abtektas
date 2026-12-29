<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Ahmet Burak Tektas: drones, robotics and simulation" src="assets/header-light.svg" width="100%">
</picture>

I'm Burak, based in Oslo. I contribute upstream to open-source drone autopilots (PX4, ArduPilot), the MAVLink, ROS 2 and flight log tooling around them, ground control and simulation tools, and build small apps and tools of my own.

<a href="https://linkedin.com/in/abtektas"><img alt="Connect on LinkedIn" src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>

### Projects

**Apps**

- **[AllDrop](https://github.com/Abtektas/alldrop)**: sends files between Linux, Windows and macOS computers on the same network, and to phones through the browser. No account, no cloud.
- **[Lectsave](https://github.com/Abtektas/lectsave)**: records lessons on Windows and Mac in 1080p60, with microphone, computer sound and a laser pointer. Trial version.
- **[Multiplears](https://github.com/Abtektas/multiplears)**: plays a Mac's audio on two or more Bluetooth headphones at once, from the menu bar. Early version.
- **[Roligmail](https://github.com/Abtektas/Roligmail)**: local-first mail client in Rust for Gmail and Microsoft 365, on macOS and Linux, with offline reading and search. Early development.
- **[Deskling](https://github.com/Abtektas/Deskling)**: macOS chat app for Apple's on-device model, with a few Mac tools and an optional daily brief of events, reminders and news.
- **[mac-miner-check](https://github.com/Abtektas/mac-miner-check)**: read-only macOS check for hidden crypto miners. A quick heuristic, not an antivirus.

**Drone tools**

- **[param-lineage](https://github.com/Abtektas/param-lineage)**: parameter history of PX4 releases since v1.12.0, with an offline upgrade check for saved parameter files.
- **[fork-preflight](https://github.com/Abtektas/fork-preflight)**: finds lines in a PX4 fork that name options, parameters or commands a newer release no longer defines.
- **[actuator-lint](https://github.com/Abtektas/actuator-lint)**: runs PX4's own control allocation code on a parameter file and reports likely configuration mistakes.

### Open-source contributions

<!-- CONTRIBUTIONS:START -->
**85** pull requests to **23** projects · ✅ 74 merged · ⏳ 5 in review · 📝 1 draft · ✖️ 5 closed

<details>
<summary><b><a href="https://github.com/PX4/PX4-Autopilot">PX4 Autopilot</a></b> · ✅ 20 merged · ⏳ 2 in review · ✖️ 1 closed<br>Drone flight stack: v1.17 to v1.18 upgrade path, parameter metadata, board configs, Offboard fixes.</summary>

- ✅ [fix(metadata): read all parameter yaml files and check none is left out](https://github.com/PX4/PX4-Autopilot/pull/29636) <sub>merged Dec 22, 2026</sub>
- ✅ [fix(kconfig): fail on undefined board symbols and drop stale ones](https://github.com/PX4/PX4-Autopilot/pull/29670) <sub>merged Dec 8, 2026</sub>
- ✅ [fix(tools): drop COM_FLTT_LOW_ACT when converting v1.17 parameter files](https://github.com/PX4/PX4-Autopilot/pull/29874) <sub>merged Dec 7, 2026</sub>
- ✅ [feat(tools): add a script to convert v1.17 parameter files \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29830) <sub>merged Nov 18, 2026</sub>
- ✅ [fix(metadata): document the parameters that moved to yaml files \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29770) <sub>merged Nov 16, 2026</sub>
- ✅ [fix(ekf2): keep v1.17 auxiliary global position settings on upgrade \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29541) <sub>merged Nov 11, 2026</sub>
- ⏳ [fix(module_config): count reverse range bits from the first channel](https://github.com/PX4/PX4-Autopilot/pull/29679) <sub>in review, opened Nov 7, 2026</sub>
- ✅ [feat(tools): add a script to convert v1.17 parameter files for v1.18](https://github.com/PX4/PX4-Autopilot/pull/29363) <sub>merged Nov 6, 2026</sub>
- ✅ [docs(instructions): require an upgrade path for removed parameters](https://github.com/PX4/PX4-Autopilot/pull/29637) <sub>merged Nov 5, 2026</sub>
- ✅ [docs(releases): add v1.17 upgrade notes for parameter files, failsafes and defaults](https://github.com/PX4/PX4-Autopilot/pull/29356) <sub>merged Nov 2, 2026</sub>
- ✅ [fix(ekf2): keep v1.17 auxiliary global position settings on upgrade](https://github.com/PX4/PX4-Autopilot/pull/29351) <sub>merged Oct 30, 2026</sub>
- ✅ [fix(metadata): document the parameters that moved to yaml files](https://github.com/PX4/PX4-Autopilot/pull/29389) <sub>merged Oct 30, 2026</sub>
- ✅ [fix(fw_mode_manager): ignore setpoints from before Offboard \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29465) <sub>merged Oct 30, 2026</sub>
- ✅ [fix(fw_mode_manager): ignore setpoints from before Offboard](https://github.com/PX4/PX4-Autopilot/pull/29279) <sub>merged Oct 27, 2026</sub>
- ✅ [fix(heater): keep v1.17 heater settings on upgrade \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29360) <sub>merged Oct 21, 2026</sub>
- ✖️ [fix(control_allocation): scale thrust by the actuators producing it](https://github.com/PX4/PX4-Autopilot/pull/28953) <sub>closed Oct 21, 2026</sub>
- ✅ [fix(heater): keep v1.17 heater settings on upgrade](https://github.com/PX4/PX4-Autopilot/pull/29354) <sub>merged Oct 20, 2026</sub>
- ✅ [fix(mc_raptor): build with clang](https://github.com/PX4/PX4-Autopilot/pull/29276) <sub>merged Oct 16, 2026</sub>
- ✅ [fix(airframes): set CA_ROTOR_COUNT in three airframe scripts](https://github.com/PX4/PX4-Autopilot/pull/29274) <sub>merged Oct 16, 2026</sub>
- ✅ [\[BACKPORT 1.18\] fix(fw_mode_manager): clear the course setpoint in Offboard \[1.18\]](https://github.com/PX4/PX4-Autopilot/pull/29025) <sub>merged Oct 8, 2026</sub>
- ✅ [fix(rover): silence missing HIWONDER_EMM_EN on builds without the driver](https://github.com/PX4/PX4-Autopilot/pull/28887) <sub>merged Oct 5, 2026</sub>
- ⏳ [fix(ekf2): stop the test replay at the end of the sensor data](https://github.com/PX4/PX4-Autopilot/pull/28958) <sub>in review, opened Oct 1, 2026</sub>
- ✅ [fix(fw_mode_manager): clear the course setpoint in Offboard](https://github.com/PX4/PX4-Autopilot/pull/28920) <sub>merged Sep 30, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/ArduPilot/pymavlink">pymavlink</a></b> · ✅ 1 merged<br>MAVLink Python library and code generators: Swift generator fix.</summary>

- ✅ [generator: Swift: use the XML bitmask attribute for option sets](https://github.com/ArduPilot/pymavlink/pull/1299) <sub>merged Dec 11, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/mavlink/qgroundcontrol">QGroundControl</a></b> · ✅ 5 merged · ✖️ 1 closed<br>Ground control station: COMMAND_INT support, flight modes, mission commands, PX4 v1.18 setup pages.</summary>

- ✅ [fix(PX4): show setup rows for parameters PX4 v1.18 and main renamed](https://github.com/mavlink/qgroundcontrol/pull/15530) <sub>merged Dec 9, 2026</sub>
- ✅ [fix(Vehicle): keep the AVAILABLE_MODES seq after downloading the modes](https://github.com/mavlink/qgroundcontrol/pull/15320) <sub>merged Oct 18, 2026</sub>
- ✅ [fix(PX4): send DO_REPOSITION as COMMAND_INT when supported](https://github.com/mavlink/qgroundcontrol/pull/15187) <sub>merged Oct 16, 2026</sub>
- ✖️ [test(Vehicle): port SetHomeTest to the current GPS position API](https://github.com/mavlink/qgroundcontrol/pull/15311) <sub>closed Oct 16, 2026</sub>
- ✅ [fix(Vehicle): send DO_SET_HOME as COMMAND_INT when supported](https://github.com/mavlink/qgroundcontrol/pull/15186) <sub>merged Oct 15, 2026</sub>
- ✅ [fix(MissionManager): restore mission commands lost to broken enum translations](https://github.com/mavlink/qgroundcontrol/pull/15185) <sub>merged Sep 29, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/ArduPilot/MAVProxy">MAVProxy</a></b> · ✅ 4 merged<br>MAVLink ground station: console completion, OpenDroneID timestamp, current parameter names.</summary>

- ✅ [tuneopt: correct the Copter 3.6 options and hint at RCn_OPTION 219](https://github.com/ArduPilot/MAVProxy/pull/1812) <sub>merged Dec 6, 2026</sub>
- ✅ [tuneopt, misc, instructor: use current parameter names](https://github.com/ArduPilot/MAVProxy/pull/1801) <sub>merged Nov 30, 2026</sub>
- ✅ [OpenDroneID: use the UTC epoch for the 2019 timestamp](https://github.com/ArduPilot/MAVProxy/pull/1767) <sub>merged Oct 8, 2026</sub>
- ✅ [rline: don't let a short completion rule break the others](https://github.com/ArduPilot/MAVProxy/pull/1765) <sub>merged Oct 1, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/ArduPilot/ardupilot">ArduPilot</a></b> · ✅ 3 merged · ⏳ 1 in review · ✖️ 1 closed<br>Drone flight stack: Sub motor detection, tailsitter setup, autotest and HAL test fixes.</summary>

- ✖️ [autotest: add Sub TetherTurns test](https://github.com/ArduPilot/ardupilot/pull/35567) <sub>closed Dec 6, 2026</sub>
- ✅ [Sub: fix two motor detection problems and add a MotorDetect autotest](https://github.com/ArduPilot/ardupilot/pull/35388) <sub>merged Dec 4, 2026</sub>
- ✅ [autotest: fix and re-enable Plane.TerrainRally](https://github.com/ArduPilot/ardupilot/pull/34517) <sub>merged Oct 12, 2026</sub>
- ⏳ [Plane: set tailsitter enable before creating the VTOL AHRS view](https://github.com/ArduPilot/ardupilot/pull/34643) <sub>in review, opened Oct 6, 2026</sub>
- ✅ [AP_HAL: fix DSP_test reading past the end of gyro_frames](https://github.com/ArduPilot/ardupilot/pull/34502) <sub>merged Oct 6, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/mavlink/rust-mavlink">rust-mavlink</a></b> · ✅ 2 merged<br>Rust MAVLink library: unknown enum values are kept, bitmasks default to no flags set.</summary>

- ✅ [dynamic: default bitmask enums to no flags set](https://github.com/mavlink/rust-mavlink/pull/582) <sub>merged Dec 5, 2026</sub>
- ✅ [bindgen: keep unknown enum values in an Unknown variant](https://github.com/mavlink/rust-mavlink/pull/580) <sub>merged Dec 3, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/gazebosim/gz-sensors">Gazebo Sensors</a></b> · ✅ 1 merged<br>Robot simulator sensor models: air pressure sensor configuration.</summary>

- ✅ [Load reference_altitude from SDF in AirPressureSensor](https://github.com/gazebosim/gz-sensors/pull/684) <sub>merged Dec 4, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/mavlink/mavlink-devguide">MAVLink Developer Guide</a></b> · ✅ 1 merged<br>MAVLink docs: ArduPilot&#x27;s current system ID parameter.</summary>

- ✅ [mavlink_id_assignment: ArduPilot system ID parameter is MAV_SYSID since 4.7](https://github.com/mavlink/mavlink-devguide/pull/804) <sub>merged Nov 26, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/PX4/pyulog">pyulog</a></b> · ✅ 3 merged<br>Python ULog parser: trailing padding, appended data, CI on current Python versions.</summary>

- ✅ [core: read data messages in the appended data sections](https://github.com/PX4/pyulog/pull/135) <sub>merged Nov 25, 2026</sub>
- ✅ [core: accept data with its trailing padding field logged](https://github.com/PX4/pyulog/pull/131) <sub>merged Nov 24, 2026</sub>
- ✅ [ci: drop Python 3.9 and test on Python 3.15](https://github.com/PX4/pyulog/pull/132) <sub>merged Nov 24, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/PX4/flight_review">Flight Review</a></b> · ✅ 1 merged<br>Web log viewer behind logs.px4.io: Airspeed plot for newer PX4 logs.</summary>

- ✅ [fix(plots): restore the Airspeed plot for PX4 v1.17+ logs](https://github.com/PX4/flight_review/pull/356) <sub>merged Nov 25, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/mavlink/mavlink">MAVLink</a></b> · ✅ 1 merged<br>MAVLink message definitions: TUNE_FORMAT marked as a bitmask.</summary>

- ✅ [common: mark TUNE_FORMAT as a bitmask](https://github.com/mavlink/mavlink/pull/2687) <sub>merged Nov 24, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/PX4/ulog_cpp">ulog_cpp</a></b> · ✅ 2 merged<br>C++ ULog reader and writer: appended data and a string bounds check.</summary>

- ✅ [feat: read appended data](https://github.com/PX4/ulog_cpp/pull/24) <sub>merged Nov 24, 2026</sub>
- ✅ [fix: check the length limit before reading in strnlen](https://github.com/PX4/ulog_cpp/pull/23) <sub>merged Nov 20, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/Auterion/px4-ros2-interface-lib">PX4 ROS 2 Interface Library</a></b> · ✅ 5 merged<br>C++ library for controlling PX4 from ROS 2: pinned px4_msgs branches, odometry docs.</summary>

- ✅ [ci: pin px4_msgs to the release branch when creating one](https://github.com/Auterion/px4-ros2-interface-lib/pull/243) <sub>merged Nov 24, 2026</sub>
- ✅ [fix(build): pin px4_msgs to release/1.16](https://github.com/Auterion/px4-ros2-interface-lib/pull/247) <sub>merged Nov 20, 2026</sub>
- ✅ [fix(build): pin px4_msgs to release/1.17](https://github.com/Auterion/px4-ros2-interface-lib/pull/246) <sub>merged Nov 20, 2026</sub>
- ✅ [fix(build): pin px4_msgs to release/1.18](https://github.com/Auterion/px4-ros2-interface-lib/pull/245) <sub>merged Nov 20, 2026</sub>
- ✅ [docs(odometry): note that vehicle_angular_velocity is not bridged by default](https://github.com/Auterion/px4-ros2-interface-lib/pull/244) <sub>merged Nov 20, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/foxglove/mcap">MCAP</a></b> · ✅ 1 merged<br>Robotics log format: empty chunks in the Swift streamed reader.</summary>

- ✅ [swift: read chunks that end without a record to emit](https://github.com/foxglove/mcap/pull/1941) <sub>merged Nov 23, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/ArduPilot/ardupilot_wiki">ArduPilot Wiki</a></b> · ✅ 8 merged · ✖️ 2 closed<br>ArduPilot documentation: current parameter names and working SITL examples.</summary>

- ✖️ [Dev: EKF2: use the current parameter names and fix parameter facts](https://github.com/ArduPilot/ardupilot_wiki/pull/8333) <sub>closed Nov 23, 2026</sub>
- ✅ [Dev: SITL parameters: fix the vibration testing example](https://github.com/ArduPilot/ardupilot_wiki/pull/8328) <sub>merged Nov 22, 2026</sub>
- ✅ [common: EKF overview: drop the removed AHRS_EKF_USE parameter](https://github.com/ArduPilot/ardupilot_wiki/pull/8324) <sub>merged Nov 20, 2026</sub>
- ✅ [Wiki: use current GPS and SITL GPS parameter names](https://github.com/ArduPilot/ardupilot_wiki/pull/8305) <sub>merged Nov 19, 2026</sub>
- ✅ [Wiki: use MAV_SYSID instead of SYSID_THISMAV](https://github.com/ArduPilot/ardupilot_wiki/pull/8291) <sub>merged Nov 14, 2026</sub>
- ✖️ [Common: use the 4.4 CAM1_TYPE and CAM1_TRIGG_DIST names](https://github.com/ArduPilot/ardupilot_wiki/pull/8279) <sub>closed Nov 12, 2026</sub>
- ✅ [Common: use the 4.5 RELAYn_PIN and RELAYn_DEFAULT names](https://github.com/ArduPilot/ardupilot_wiki/pull/8264) <sub>merged Nov 12, 2026</sub>
- ✅ [Plane: use the 4.7 Q_P_D_POS_P name in altitude tuning](https://github.com/ArduPilot/ardupilot_wiki/pull/8263) <sub>merged Nov 10, 2026</sub>
- ✅ [Dev: use the 4.7 rangefinder MIN and MAX names in SITL examples](https://github.com/ArduPilot/ardupilot_wiki/pull/8254) <sub>merged Nov 9, 2026</sub>
- ✅ [Common, Sub: use the 4.7 position controller parameter names](https://github.com/ArduPilot/ardupilot_wiki/pull/8253) <sub>merged Nov 8, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/bluenviron/gomavlib">gomavlib</a></b> · ✅ 1 merged<br>Go MAVLink library: CRC extra of messages with a single char field.</summary>

- ✅ [fix(message): exclude the length of single char fields from CRC extra](https://github.com/bluenviron/gomavlib/pull/313) <sub>merged Nov 22, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/astroautomata/PySR">PySR</a></b> · ✅ 1 merged<br>Symbolic regression library: DataFrame column names.</summary>

- ✅ [fix: keep DataFrame column names that are str subclasses](https://github.com/astroautomata/PySR/pull/1441) <sub>merged Nov 22, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/mavlink/mavros">MAVROS</a></b> · ✅ 1 merged<br>MAVLink to ROS 2 bridge: missing PX4 flight modes.</summary>

- ✅ [mavros: add missing PX4 custom modes and POSCTL sub modes](https://github.com/mavlink/mavros/pull/2371) <sub>merged Nov 21, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/PX4/PX4-gazebo-models">PX4 Gazebo Models</a></b> · ⏳ 1 in review<br>Simulation models for PX4: joint names in the differential rover.</summary>

- ⏳ [fix(rover_differential): give the rear caster joint its own name](https://github.com/PX4/PX4-gazebo-models/pull/168) <sub>in review, opened Nov 11, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/PX4/flight-review-rs">flight-review-rs</a></b> · 📝 1 draft<br>Flight log analysis: analyzer for lost EKF position aiding.</summary>

- 📝 [Add position_aiding_loss analyzer](https://github.com/PX4/flight-review-rs/pull/58) <sub>draft, opened Nov 6, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/absmach/magistrala">Magistrala</a></b> · ✅ 3 merged<br>IoT platform: message reader time bounds, CLI docs, certificate Makefile.</summary>

- ✅ [MG-3148 - Document the users commands in the CLI README](https://github.com/absmach/magistrala/pull/3627) <sub>merged Oct 7, 2026</sub>
- ✅ [MG-3628 - Write the certificate configs without the GNU Make 4 file function](https://github.com/absmach/magistrala/pull/3629) <sub>merged Oct 7, 2026</sub>
- ✅ [MG-3621 - Use the created column for time bounds of JSON formats](https://github.com/absmach/magistrala/pull/3623) <sub>merged Oct 1, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/carla-simulator/carla">CARLA</a></b> · ✅ 10 merged<br>Autonomous-driving simulator: Python API agents, examples and docs.</summary>

- ✅ [docs: fix broken internal links](https://github.com/carla-simulator/carla/pull/9927) <sub>merged Oct 5, 2026</sub>
- ✅ [docs: fix code examples in the guides that fail when run](https://github.com/carla-simulator/carla/pull/9922) <sub>merged Oct 2, 2026</sub>
- ✅ [fix(python): report spawn failures in the collision determinism smoke test](https://github.com/carla-simulator/carla/pull/9923) <sub>merged Oct 2, 2026</sub>
- ✅ [docs(python): fix the Python API snippets and remaining keyword names](https://github.com/carla-simulator/carla/pull/9921) <sub>merged Oct 1, 2026</sub>
- ✅ [fix(python): import sys in the manual_control examples](https://github.com/carla-simulator/carla/pull/9920) <sub>merged Oct 1, 2026</sub>
- ✅ [docs(python): use the bindings' keyword argument names](https://github.com/carla-simulator/carla/pull/9918) <sub>merged Sep 30, 2026</sub>
- ✅ [docs: update walker skeleton tutorial to the current bone API](https://github.com/carla-simulator/carla/pull/9915) <sub>merged Sep 30, 2026</sub>
- ✅ [docs: state that actor velocities use world coordinates](https://github.com/carla-simulator/carla/pull/9916) <sub>merged Sep 30, 2026</sub>
- ✅ [fix(agents): handle a missing incoming waypoint in BehaviorAgent](https://github.com/carla-simulator/carla/pull/9912) <sub>merged Sep 29, 2026</sub>
- ✅ [fix(python): honour --show-* flags in no_rendering_mode map cache](https://github.com/carla-simulator/carla/pull/9910) <sub>merged Sep 29, 2026</sub>

</details>

<details>
<summary><b><a href="https://github.com/ollama/ollama">Ollama</a></b> · ⏳ 1 in review<br>Local LLM runtime: Gemma 4 mixture-of-experts loading on Apple Silicon.</summary>

- ⏳ [mlxrunner: load gemma4 experts in the mlx-lm switch_glu layout](https://github.com/ollama/ollama/pull/18631) <sub>in review, opened Sep 24, 2026</sub>

</details>
<!-- CONTRIBUTIONS:END -->

<sub>Last updated Dec 25, 2026 by [GitHub Actions](.github/workflows/update-readme.yml)</sub>
