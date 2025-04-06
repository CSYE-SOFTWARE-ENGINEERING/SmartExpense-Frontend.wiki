# SmartExpense Frontend – Project Wiki

Welcome to the **SmartExpense Frontend** wiki! This document provides a comprehensive overview of the project, including purpose, setup, features, and contribution guidelines.

---

## Overview

**SmartExpense** is a responsive and intuitive web application that allows users to manage their personal expenses, analyze financial habits, and visualize spending trends. This frontend repository handles the user interface and interactions of the system using modern web technologies.

- **Repository:** [[SmartExpense Frontend](https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Frontend/)](https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Frontend/)
- **Main Tech Stack:** React, Tailwind CSS, JavaScript, Axios
- **Backend Repo:** [[SmartExpense Backend](https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Backend/)](https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Backend/) (if available)

---

## Features

- User authentication and onboarding
- Dashboard with expense analytics
- Create, edit, and delete expense entries
- Chart visualizations (e.g., pie, line charts)
- Category-based filtering
- Light/Dark theme support

---

## Tech Stack

- **Frontend Framework:** React
- **UI Styling:** Tailwind CSS
- **Routing:** React Router
- **State Management:** React Hooks
- **API Communication:** Axios

---

## Project Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Frontend.git
   cd SmartExpense-Frontend
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the development server:**

   ```bash
   npm run dev
   ```

4. **Environment Variables:**
   Create a `.env` file in the root directory:

   ```env
   VITE_API_URL=http://localhost:8000/api
   ```

---

## Project Structure

```
src/
├── assets/          # Static assets
├── components/      # Reusable UI components
├── pages/           # Route-based pages
├── services/        # API functions
├── contexts/        # Context providers
├── App.jsx          # Root component
└── main.jsx         # Entry point
```

---

## Testing

This project currently uses basic browser testing. More test coverage (unit/e2e) can be added using tools like Jest and Cypress.

---

## Contribution Guidelines

We welcome contributions! Please follow the steps below:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes with clear messages.
4. Push to your fork and create a Pull Request.

---

## License

This project is open-sourced under the [[MIT License](https://github.com/CSYE-SOFTWARE-ENGINEERING/SmartExpense-Frontend/wiki/Home/LICENSE)](LICENSE).

---

## Maintainers

- [[Project Team @ CSYE Software Engineering](https://github.com/CSYE-SOFTWARE-ENGINEERING)](https://github.com/CSYE-SOFTWARE-ENGINEERING)

For any questions or feature requests, feel free to open an issue.