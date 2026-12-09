# Smart Campus Parking - Exercise 6 Submission

## Team Details
* **Student 1:** Yair Zaidsher | 206019747
* **Student 2:** Asaf Shochat | 318736287
* **Student 3:** Dana Weiss | 208103903
* **GitHub Repository:** [https://github.com/AsafCodes/PracticeFive](https://github.com/AsafCodes/PracticeFive)
* **Branch & Solution Commit:** `main` | [`92b2ba6`](https://github.com/AsafCodes/PracticeFive/commit/92b2ba694e2eabc04c2aaf28797f17b876efdbe2) (all TODOs 1-5 implemented)
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 4-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched from Ex5).
* **Layer 3 (`parking-common` + `parking-server`):** Immutable `Serializable` DTO records and solved MySQL Optimistic Locking server (untouched from Ex5).
* **Layer 3 (`parking-client` -> `ParkingClientService`):** Decoupled async client gateway exposing `CompletableFuture` methods (`subscribeZoneAsync`, `reserveSpotAsync`, `releaseSpotAsync`) with zero MySQL and zero JavaFX imports.
* **Layer 4 (`parking-client` -> `il.ac.braude.parking.client.ui`):** Modern JavaFX 25 GUI styled with AtlantaFX 3.0.0 (`PrimerLight` / `PrimerDark`), designed with Gluon Scene Builder 25 (`parking-board.fxml`), enforcing strict ECB separation and `Platform.runLater(...)` thread safety.

## Build & Run Instructions
1. Execute `ex6/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex6/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25, Language level `SDK default` / `25`) and click **Sync All Maven Projects** (`Ctrl + Shift + O`).
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest` (1/1), `ParkingServerIntegrationTest` (5/5), `ParkingClientServiceTest` (2/2), and `ParkingBoardControllerTest` (5/5).
4. Live multi-window demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)`, then launch `2. JavaFX Client - Student 1 (S-1001)` and `3. JavaFX Client - Student 2 (S-2002)` (plus optional `4. Legacy ConsoleClient` for CLI + GUI interoperability).

## Thread Safety & AI Verification Summary
* **Non-Blocking UI (`TODO 1 & 2`):** Replaced blocking network calls with `CompletableFuture` chains so the JavaFX Application Thread remains responsive.
* **Thread Confinement (`TODO 3`):** Wrapped `onSpotUpdated` live pushes in `Platform.runLater(...)`, verified empirically via `Platform.isFxApplicationThread()` in `test03`.
* **Conflict UX & Clean Shutdown (`TODO 4`):** Handled `ResponseStatus.CONFLICT` with user-visible feedback + quiet table reload, and wired `onWindowClose()` to `service.disconnect()`.
* **AI Workflows:** Used AI for JavaFX thread-safety review (`TODO 3`) and to generate the server-crash UI resilience test (`test05`).

## Verification Checklist
- [x] `OcsfPlusFrameworkTest` (1/1) - PASSED
- [x] `ParkingServerIntegrationTest` (5/5) - PASSED
- [x] `ParkingClientServiceTest` (2/2) - PASSED
- [x] `ParkingBoardControllerTest` (5/5, including AI-generated `test05`) - PASSED

## Verification Screenshots
| # | Evidence | Screenshot |
|---|----------|------------|
| 1 | `OcsfPlusFrameworkTest` (1/1) + `ParkingServerIntegrationTest` (5/5) | [01](docs/screenshots/01_baseline_ocsf_and_server_tests.png) |
| 2 | `ParkingClientServiceTest` (2/2) - non-blocking async gateway (TODO 1) | [02](docs/screenshots/02_parking_client_service_tests.png) |
| 3 | `ParkingBoardControllerTest` (5/5, incl. AI-generated `test05`) | [03](docs/screenshots/03_parking_board_controller_tests.png) |
| 4 | `test03` FAILURE before fixing TODO 3 (THREADING BUG DETECTED) | [04](docs/screenshots/04_test03_failure_before_todo3_fix.png) |
| 5 | AI Workflow #1 - JavaFX thread-safety review | [05](docs/screenshots/05_ai_workflow1_thread_safety_review.png) |
| 6 | AI Workflow #2 - generated `test05_serverCrashUpdatesBadgeAndDisablesButtons` | [06](docs/screenshots/06_ai_workflow2_test05_generation.png) |
| 7 | `parking-board.fxml` in Gluon Scene Builder 25.0.0 (`fx:id="subscribeButton"`, `#onSubscribeClicked`) | [07](docs/screenshots/07_scene_builder_parking_board_fxml.png) |
| 8a | Live multi-window sync: S-1001 (Light) + S-2002 (Dark) after reserving A-01 | [08a](docs/screenshots/08a_live_multiwindow_sync_after_reservation.png) |
| 8b | Server console after closing both windows - `total connected: 0` | [08b](docs/screenshots/08b_server_console_clean_disconnect.png) |

![Live multi-window sync](docs/screenshots/08a_live_multiwindow_sync_after_reservation.png)
