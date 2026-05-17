# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Run all commands from the `todo-angular-firebase-demo/` directory.

```bash
npm start            # Dev server at localhost:4200
npm run build        # Production build to ./dist (sw-precache runs after automatically)
npm run lint         # Lint TypeScript files
npm test             # Unit tests via Karma/Jasmine (watch mode)
npm run e2e          # End-to-end tests via Protractor
```

There is no built-in command to run a single test file — Karma runs all specs by default. To isolate, use `fdescribe`/`fit` in the spec file.

## Architecture

Angular 4 module-based SPA with three feature modules and a Firebase Realtime Database backend.

### Module breakdown

**`FirebaseModule`** (`src/app/firebase/`)  
Bootstraps AngularFire2 (`AngularFireModule`, `AngularFireAuthModule`, `AngularFireDatabaseModule`). Firebase credentials come from `src/environments/firebase.ts`, which is imported by `environment.ts`. To target a different Firebase project, update `src/environments/firebase.ts` and `.firebaserc`.

**`AuthModule`** (`src/app/auth/`)  
- `AuthService` wraps `AngularFireAuth`, exposing `authenticated$` and `uid$` as RxJS observables derived from `afAuth.authState`.
- Supports anonymous, Google, GitHub, Twitter, and Facebook sign-in via `signInWithPopup`.
- Route `''` (root) renders `SignInComponent`, protected by `RequireUnauthGuard` (redirects authenticated users away).
- `RequireAuthGuard` (used by TasksModule) redirects unauthenticated users to root.

**`TasksModule`** (`src/app/tasks/`)  
- Route `/tasks` renders `TasksComponent`, protected by `RequireAuthGuard`.
- `TasksService` stores tasks at `/tasks/{uid}` in Firebase Realtime Database.
- Filtering (all/active/completed) is driven by a `ReplaySubject<filter>` piped through `switchMap`: when filter is `null` it returns the full list; otherwise it queries `orderByChild('completed').equalTo(filter)`.
- Components: `TasksComponent` (container), `TaskListComponent`, `TaskItemComponent`, `TaskFormComponent`.
- `AutoFocusDirective` manages input focus on task edit.

### Data model

Tasks are stored per-user: `/tasks/{uid}/{taskKey}` — each task has at minimum `{ title: string, completed: boolean }`. The `completed` field is indexed server-side for the filter queries.

### Service Worker

`npm run build` runs `sw-precache` (configured in `sw-precache.config.js`) after the Angular build, generating a service worker for offline asset caching.

### CI

CircleCI config is in `circle.yml`. Firebase deployment uses `firebase-tools`; see README for the deploy workflow.
