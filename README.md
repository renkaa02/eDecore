# eDecor – Explainable AI Framework for Automated Interior Design, Lighting, and Space Utilization

## 1. Project Overview

eDecor is an academic web-based interior-design prototype focused on room planning and efficient use of available space. It provides an interactive studio for exploring room types, design styles, colour palettes and layout suggestions. The project also includes user registration and login, activity tracking, and an administrator dashboard.

The current prototype demonstrates the application interface and its supporting authentication and analytics backend. The included Kaggle floor-plan dataset is provided as a related research/reference resource; this README does not claim that the dataset is automatically used to train or run an AI model in the current application.

## 2. Objectives

- Explore how room layouts and spatial arrangements can support interior-planning decisions.
- Provide an interactive interface for selecting room types, design styles and colour palettes.
- Demonstrate furniture-placement and space-utilization concepts.
- Provide user authentication and basic usage analytics.
- Document a floor-plan image dataset relevant to interior-space planning.

## 3. Technologies

| Technology | Use |
|---|---|
| HTML | Webpage structure |
| CSS | Interface styling and layout |
| JavaScript | Client-side interactions |
| Node.js | Backend runtime |
| Express.js | HTTP server and API routes |
| JSON | Local data storage |
| bcryptjs | Password hashing |
| JSON Web Token (JWT) | User-session authentication |
| jsdom | Automated DOM-based authentication-flow test |

## 4. Main Application Features

- Interactive interior-design studio.
- Room-type and design-style selection.
- Colour-palette selection and lighting-related interface features.
- Room-photo upload interface.
- User registration, login and logout.
- Feature-usage event tracking for authenticated users.
- Admin statistics page with user and activity information.

Feature availability is based on the supplied prototype implementation. The project should not be described as a production-ready design or measurement system.

## 5. Dataset

**Dataset name:** Interior Space Measurement Dataset  
**Kaggle publisher:** renukape  
**Dataset page:** https://www.kaggle.com/datasets/renukape/interior-space-measurement-dataset

The dataset archive is included under `dataset/`. It contains residential interior/floor-plan reference files, including images associated with rooms and spaces such as bedrooms, kitchens, washrooms, storage areas and apartment layouts. The archive contains 72 image files and one DOCX file at the time this submission ZIP was prepared.

The dataset is relevant as a visual reference resource for interior-space planning, room-layout exploration and related academic work. Its inclusion does not by itself mean that the application loads the archive or uses it to train an AI model.

Please consult the Kaggle dataset page for the authoritative description, usage terms and licence. Retain the source attribution and follow the licence conditions if redistributing or reusing the dataset.

## 6. Project Structure

```text
project_pbl/
├── index.html
├── admin.html
├── server.js
├── package.json
├── package-lock.json
├── README.md
├── .gitignore
├── data/
│   └── db.json
├── dataset/
│   ├── dataset_info.txt
│   └── measurement's-20261109T183302Z-1-001.zip
├── test-auth-flow.js
└── poster_5040.pdf
```

## 7. Requirements

- Node.js (LTS version recommended)
- npm (installed with Node.js)
- A modern web browser

## 8. Installation and Execution

1. Extract the submitted ZIP file.
2. Open a terminal in the `project_pbl` folder (the folder containing `package.json`).
3. Install the project dependencies:

   ```bash
   npm install
   ```

4. Start the application:

   ```bash
   npm start
   ```

5. Open the application in a browser:

   `http://localhost:3000`

The administrator page is available at:

`http://localhost:3000/admin.html`

The default development admin key is `edecor-admin`. For a demonstration, it can be overridden using the `ADMIN_KEY` environment variable. The JWT secret can similarly be overridden using `JWT_SECRET`. Do not use the development defaults for a publicly deployed application.

## 9. Data Storage

Application data is stored locally in `data/db.json`. The file contains these top-level collections:

- `users` – registered user records, including password hashes.
- `logins` – sign-up and login activity records.
- `events` – tracked feature-usage events.

The submitted database is intentionally initialized with empty collections so that no previous test-account information is included. New records may be created when the application is run and tested.

## 10. API Summary

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/signup` | Create a user account |
| POST | `/api/login` | Authenticate a user |
| GET | `/api/me` | Return the authenticated user's information |
| POST | `/api/track` | Record an authenticated feature-usage event |
| GET | `/api/admin/stats` | Return admin statistics; requires the `x-admin-key` header |

## 11. Automated Test

The project includes `test-auth-flow.js`, which exercises the sign-up, login-gated interaction, generate action, logout and admin-statistics flow using the local server and jsdom.

Run the test from the `project_pbl` directory:

```bash
npm test
```

The test script reports the individual checks and exits with a success or failure status. The test temporarily uses the local JSON database and restores its original contents when it finishes.

## 12. Limitations and Future Scope

- Connect the floor-plan dataset to a clearly defined image-processing or machine-learning pipeline if automated dataset-driven analysis is required.
- Improve room-dimension extraction and layout understanding.
- Develop more robust furniture-placement recommendations.
- Extend lighting recommendations and space-utilization evaluation.
- Add persistent database storage and stronger production security before public deployment.

## 13. Project Information

**Project title:** Explainable AI Framework for Automated Interior Design, Lighting, and Space Utilization  
**Application name:** eDecor  
**Project type:** Academic Project-Based Learning (PBL)  
**Dataset:** Interior Space Measurement Dataset (Kaggle)  
**Developer:** Renuka Pedhekar
