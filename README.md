# Sales Team Dashboard



This project was built as a learning exercise to practice React, database integration, asynchronous operations, form handling, and frontend error handling.

## Features

- **Sales Dashboard:** Displays sales metrics grouped by sales representative.
- **Bar Chart Visualization:** Visualizes sales performance using React Charts.
- **Add New Deal:** Allows users to submit a sales representative and deal amount.
- **Supabase Integration:** Fetches and inserts sales data into a PostgreSQL database through Supabase.
- **Realtime Updates:** Automatically refreshes dashboard metrics when the `sales_deals` table changes.
- **Form State Management:** Uses React's `useActionState` to handle form submissions, pending states, and errors.
- **Error Handling:** Displays submission errors to users and logs database errors to the console.
- **Accessibility:** Includes accessible form labels, ARIA attributes, and screen-reader descriptions.

## Tech Stack

| Technology        | Purpose                                                  |
| ----------------- | -------------------------------------------------------- |
| React 19          | UI and component development                             |
| Vite              | Development server and build tool                        |
| Supabase          | Backend, PostgreSQL database, and realtime subscriptions |
| React Charts      | Sales data visualization                                 |
| JavaScript (ES6+) | Application logic                                        |
| CSS               | Styling and layout                                       |
| ESLint            | Code quality and linting                                 |

## Project Structure

```text
src/
├── App.jsx               # Main application component
├── main.jsx              # React entry point
├── Header.jsx            # Dashboard header
├── Dashboard.jsx         # Metrics fetching and chart
├── Form.jsx              # Add deal form and submission
├── supabase-client.js    # Supabase client configuration
└── index.css             # Global styling

index.html                # HTML entry point
package.json              # Dependencies and scripts
vite.config.js            # Vite configuration
eslint.config.js          # ESLint configuration
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Supabase

Create a Supabase project and configure the required database table.

The application expects a table named `sales_deals` with the following columns:

| Column  | Purpose                   |
| ------- | ------------------------- |
| `name`  | Sales representative name |
| `value` | Deal amount               |

Configure your Supabase credentials in a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_KEY=your_supabase_anon_key
```

Make sure your Supabase database permissions and Row Level Security policies allow the required read and insert operations.

**Important:** Never expose your Supabase service role key in frontend code.

### 4. Start the Development Server

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## How It Works

### Dashboard

The `Dashboard.jsx` component:

- Fetches sales data from Supabase.
- Aggregates deal values by sales representative.
- Stores the retrieved metrics in React state.
- Displays the data using a bar chart.
- Subscribes to Supabase realtime database changes.
- Refetches metrics when the database changes.
- Removes the realtime subscription when the component unmounts.

### Form Submission

The `Form.jsx` component:

- Uses React's `useActionState` to manage form submission.
- Extracts the selected representative and deal amount from `FormData`.
- Inserts the new deal into Supabase.
- Returns an error state if the insertion fails.
- Displays a pending state while submitting.
- Shows an error message if submission fails.

## Testing Scenarios

Testing should cover both successful application behavior and failure handling.

### Happy Path Testing

| Scenario                              | Expected Result                                    |
| ------------------------------------- | -------------------------------------------------- |
| Dashboard loads with database records | Sales chart displays the available metrics         |
| User selects a sales representative   | Correct representative is selected                 |
| User enters a valid deal amount       | Amount is accepted                                 |
| User submits a valid deal             | Deal is inserted into Supabase                     |
| Deal insertion succeeds               | Form submission completes without an error         |
| Database changes                      | Dashboard metrics refresh through realtime updates |

### Sad Path Testing

| Scenario                                            | Expected Result                                                                  |
| --------------------------------------------------- | -------------------------------------------------------------------------------- |
| Supabase returns a database error during insertion  | Error is logged and displayed to the user                                        |
| User submits an invalid or negative amount          | Input validation should prevent invalid submission                               |
| User submits while a previous submission is pending | Submit button and inputs remain disabled                                         |
| Supabase fetch fails                                | Error is logged and dashboard remains stable                                     |
| Database connection is unavailable                  | Application should handle the failure without crashing                           |
| Realtime subscription encounters an issue           | Dashboard should remain usable and recover through a subsequent successful fetch |

### Edge Cases

- Database contains no sales records.
- A sales representative has multiple deals.
- A deal has a value of zero.
- The same representative is selected repeatedly.
- Realtime events arrive while the dashboard is already fetching data.
- The user refreshes the application after adding a deal.

*Note: These are testing scenarios and expected behaviors, not a claim that every case has already been tested or fully implemented.*

## Available Scripts

### Development

```bash
npm run dev
```

Starts the Vite development server.

### Production Build

```bash
npm run build
```

Builds the application for production.

### Preview Production Build

```bash
npm run preview
```

Runs a local preview of the production build.

### Lint

```bash
npm run lint
```

Runs ESLint to check for code quality issues.

## Learning Objectives

This project provides practical experience with:

- React component architecture
- React state management using `useState`
- Side effects and lifecycle behavior using `useEffect`
- Async functions and database operations
- Form submission using React's `useActionState`
- Handling pending and error states
- Fetching and aggregating backend data
- Realtime database subscriptions
- Data visualization with React Charts
- Happy path, sad path, and edge case testing
- Accessibility considerations in React applications

## Future Improvements

- Add automated unit and integration tests.
- Improve loading and empty states.
- Add form validation and more informative error messages.
- Add sales representative filtering.
- Display total sales and additional performance metrics.
- Improve realtime connection failure handling.
- Add authentication and role-based access control.
- Improve responsive design for mobile devices.

---

**Project Type:** React Learning Project

**Focus:** Frontend Development, Backend Integration, Database Operations, and Error Handling
