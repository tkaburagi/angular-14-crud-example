---
name: testing-angular-crud
description: Test the Angular CRUD example app end-to-end. Use when verifying Angular upgrade changes, UI rendering, routing, or form functionality.
---

# Testing Angular CRUD Example App

## Prerequisites
- Node.js 22+ and npm installed
- Dependencies installed: `npm install` in the project root
- Chrome/Chromium available for Karma unit tests

## Running Unit Tests
```bash
cd /home/ubuntu/angular-14-crud-example
npx ng test --watch=false --browsers=ChromeHeadlessNoSandbox
```
- The `--no-sandbox` flag is required in the Devin environment (configured in `karma.conf.js`)
- Expect 7 tests across 5 specs (AppComponent, AddTutorial, TutorialDetails, TutorialsList, TutorialService)

## Running the Dev Server
```bash
npx ng serve --port 8081
```
- The app will be available at `http://localhost:8081/`
- Default route `/` redirects to `/tutorials`

## UI Test Checklist

### 1. Tutorials List Page (`/tutorials`)
- Dark navbar visible with "bezKoder" brand, "Tutorials" and "Add" nav links
- Search input with placeholder "Search by title" and "Search" button
- "Tutorials List" heading (h4)
- "Remove All" button (red, Bootstrap btn-danger)
- No Angular error overlay

### 2. Add Tutorial Page (`/add`)
- Navigate via "Add" link in navbar or directly to `/add`
- Form with "Title" label + input, "Description" label + input
- Green "Submit" button (Bootstrap btn-success)
- Type in both fields to verify ngModel two-way binding works

### 3. Navigation / Routing
- Click "Tutorials" → URL changes to `/tutorials`, list page renders
- Click "Add" → URL changes to `/add`, form renders
- Router-outlet correctly swaps content (no stale content from previous route)

### 4. Bootstrap CSS
- Navbar has dark background (bg-dark class)
- Buttons have colored backgrounds (red for Remove All, green for Submit)
- Form inputs have borders and proper height
- This verifies the CSS import path works with the current build system

## Known Considerations
- **No backend**: The app calls `localhost:8080` for API operations. Without a backend, the tutorials list will be empty and CRUD operations will fail with HTTP errors. This is expected for frontend-only testing.
- **Console access**: The browser console tool may not work if Chrome foreground detection fails. Verify absence of Angular errors by checking that the app renders without error overlays and all routing/binding works.
- **Build verification**: Run `npx ng build` to verify production build. Check that bundle sizes are reasonable (initial ~490 kB as of Angular 21).
- **esbuild**: The app uses the `application` builder (esbuild). CSS imports must not use the `~` prefix (webpack-only syntax).

## Devin Secrets Needed
No secrets required. This is a frontend-only app with no authentication.
