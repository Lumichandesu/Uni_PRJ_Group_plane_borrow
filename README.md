# SkyChauffeur: Flutter app and Node.js API for borrowing and returning airplanes

SkyChauffeur is a university group project that manages a small fleet of training airplanes. Students request an airplane for a date range, lecturers approve or reject the request, and staff maintain the fleet and record returns. It is built with Flutter (Dart) for the mobile app, Node.js with Express for the API, and MySQL for storage. The repository also contains a standalone browser demo that needs no setup. It is a coursework project, not a production system.

## Roles

The `users.role_id` column decides which screens the Flutter app opens.

| Role | `role_id` | Screens (in `lib/Desige/`) |
| :--- | :---: | :--- |
| Student | 1 | Browse airplanes, submit a borrow request, see own requests, see own history |
| Staff | 2 | Add, edit and delete airplanes, record returns, view a dashboard and history |
| Lecturer | 3 | Review pending requests, approve or reject, view the fleet, dashboard and history |

## Try the browser demo

The `mock-web-app/` folder is a plain HTML, CSS and JavaScript version with sample data kept in the browser's `localStorage`. It does not talk to the API or the database.

1. Open `mock-web-app/index.html` in any browser.
2. Switch between Student, Lecturer and Staff in the header.
3. Use the reset button (the interface text is in Thai) to restore the sample data.

## Run the full stack

You need MySQL (or XAMPP), Node.js and the Flutter SDK (Dart 3.3 or newer, see `pubspec.yaml`).

1. Create the database and seed data. The script creates the `plane_borrow` database itself:
   ```bash
   mysql -u root -p < database.sql
   ```
2. Configure and start the API:
   ```bash
   cp .env.example .env
   npm install
   npm start
   ```
   Set `JWT_SECRET` and the `DB_*` values in `.env`. If `JWT_SECRET` is missing the server prints a notice and falls back to a built-in development secret, so always set your own. The server listens on port 3000 (hard-coded in `server.js`).
3. Point the app at the API in `lib/api_config.dart`. The default `http://10.0.2.2:3000` works for the Android emulator. Use `localhost` for an iOS simulator or web, or your computer's LAN address for a physical phone.
4. Run the app:
   ```bash
   flutter pub get
   flutter run
   ```

`database.sql` seeds three accounts, `student1`, `staff1` and `lecturer1`, plus sample airplanes. The password for the seeded accounts is documented in comments inside `database.sql`; change it before using the database for anything other than local testing.

## Database

Four tables are defined in `database.sql`: `users`, `plane`, `rqtPlane` (borrow requests) and `history`.

- `plane.status`: 1 available, 2 borrowed, 0 unavailable.
- `rqtPlane.rqtStatus`: 0 pending, 1 approved, 2 rejected.

## API routes

Defined in `server.js`:

| Method | Route | Purpose |
| :--- | :--- | :--- |
| POST | `/register`, `/login` | Create a user; log in and receive a JWT valid for one hour |
| GET | `/plane`, `/plane/:planeID` | List airplanes; get one |
| POST | `/addplane` | Add an airplane |
| PUT | `/updateplane/:planeID` | Edit an airplane |
| DELETE | `/plane/:planeID` | Delete an airplane |
| GET | `/asset-status` | Counts of available, borrowed and unavailable airplanes |
| POST | `/student/rent` | Submit a borrow request |
| GET | `/RequestStudent/:rqtBy` | A student's requests (the only route that checks the JWT) |
| GET | `/RequestLecture` | Requests for lecturers to review |
| PUT | `/UpdateRequestStatus` | Approve or reject a request |
| GET | `/Returnplane` | Airplanes currently out |
| PUT | `/UpdateReturnStatus/:rqtBy` | Record a return |
| PUT | `/DashboardStaff`, `/DashboardLecture` | Dashboard figures |
| POST | `/HistoryStudent/:rqtBy`, `/HistoryLecture/:approved`, `/HistoryStudentByLender/:lenderId`, `/HistoryStaff` | History lists |

Known limitations: apart from `/RequestStudent/:rqtBy`, the routes do not check the token or the caller's role, so the role split is enforced only by the Flutter screens. Passwords are hashed with unsalted SHA-256, although `bcrypt` is listed in `package.json`. Both are fine for a class demo and should be fixed before any real deployment.

## Project layout

```text
lib/                Flutter app (main.dart, api_config.dart, pages/, Desige/{student,lecture,Staff})
android/ ios/ web/  Flutter platform folders (also linux/, macos/, windows/)
assets/images/      Airplane pictures used by the app
mock-web-app/       Standalone browser demo
server.js           Express API
database.sql        MySQL schema and seed data
```

## Tech

- Flutter with the `http`, `shared_preferences`, `image_picker` and `intl` packages
- Node.js, Express, `mysql2`, `jsonwebtoken`, `dotenv`, `cors`
- MySQL
- Android build uses Android Gradle Plugin 9.4.1 and Gradle 9.7.1

There are no automated tests in the repository.
