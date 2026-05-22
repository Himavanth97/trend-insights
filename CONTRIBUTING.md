# Contributing to Trend Insights Analyzer

We are thrilled that you are interested in contributing! To maintain a high standard of quality, please follow the guidelines outlined below.

---

## 1. Local Development Setup

To set up a local development environment, make sure you have **Node.js** (v18+) and **npm** installed.

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Himavanth97/trend-insights.git
   cd trend-insights
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start the Dev Server**:
   ```bash
   npm run dev
   ```
   Open your browser and navigate to `http://localhost:5173` (or the port specified in terminal output).

---

## 2. Code Quality & Standards

* **Aesthetics & Design**: We place a massive emphasis on visual design. Any new component or UI modification must match our design system (slate grids, clean gradients, responsive layout). Do not use ad-hoc style classes; instead, utilize the custom CSS variables defined in `src/index.css`.
* **Clean Code**: Follow ES6+ conventions. Use functional components and modern React hooks (`useState`, `useEffect`, `useMemo`).
* **Linting**: Ensure code satisfies ESLint rules before submitting:
  ```bash
  npm run lint
  ```

---

## 3. Writing and Running Tests

We use **Vitest** for testing because it is extremely fast and integrates seamlessly with Vite.

* **Run Unit Tests**:
  ```bash
  npm run test
  ```
* Ensure that any new helper function, component logic, or state behavior is backed by a unit test in `src/App.test.jsx` or a dedicated test file.

---

## 4. Branching & Pull Requests

1. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/your-awesome-feature
   ```
2. **Commit Changes**: Use descriptive commit messages (e.g. `feat: add category-specific analytics breakdown`).
3. **Push & Open a Pull Request**: Push your branch to GitHub and open a pull request targeting the `main` branch. Ensure the dev build and tests pass before requesting review.
