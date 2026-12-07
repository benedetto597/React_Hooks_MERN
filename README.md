# React Hooks & MERN Practice

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-Testing-C21325?logo=jest&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Hands-on practice exercises covering modern JavaScript (ES6+), React 18 functional components, the `useState` hook, `PropTypes` validation, and Jest unit testing. Built as three self-contained modules that progress from CDN-loaded JSX to Create React App workspaces with automated tests.

> **Archived practice repository** — React Hooks & MERN study exercises (April 2022). Archived after completing the initial JavaScript, React fundamentals, `useState`, and Jest unit-testing modules; no Express or MongoDB backend was added to this repository.

## Overview

This repository captures an incremental path into React development:

- **Module 1 (`01_IntroReact`)**: Renders JSX directly in the browser using React 16, ReactDOM 16, and Babel Standalone loaded from unpkg CDN—no build step required.
- **Module 2 (`02_ModernJS`)**: A Create React App sandbox containing 12 focused ES6+ scripts (immutability with spread, destructuring, ES modules, promises, `fetch`, and `async`/`await`) backed by a sample superhero dataset.
- **Module 3 (`03_CounterApp`)**: A React 18 application (`createRoot`) implementing two functional components (`PrimeraApp` and `CounterApp` with `useState`), runtime prop validation via `PropTypes` and `defaultProps`, and a Jest unit-test suite covering both pure JS modules and component rendering.

## Features

Each module and exercise targets a specific set of JavaScript, React, or testing concepts:

| Module / Exercise | Hooks & concepts practiced |
|---|---|
| [01_IntroReact/index.html](01_IntroReact/index.html) | JSX compilation with Babel Standalone, `ReactDOM.render`, mounting into `#root` via CDN |
| [02_ModernJS/src/bases/01_variables.js](02_ModernJS/src/bases/01_variables.js) | `const`, `let`, and block scoping |
| [02_ModernJS/src/bases/02_template_string.js](02_ModernJS/src/bases/02_template_string.js) | Template literals and expression interpolation |
| [02_ModernJS/src/bases/03_objetos_literales.js](02_ModernJS/src/bases/03_objetos_literales.js) | Object literals, `console.table`, shallow cloning with object spread (`{...obj}`) |
| [02_ModernJS/src/bases/04_arreglos.js](02_ModernJS/src/bases/04_arreglos.js) | Immutable array updates with spread (`[...arr, item]`), `Array.prototype.map` |
| [02_ModernJS/src/bases/05_funciones.js](02_ModernJS/src/bases/05_funciones.js) | Function expressions, arrow functions, implicit object returns |
| [02_ModernJS/src/bases/06_desestructuracion_objetos.js](02_ModernJS/src/bases/06_desestructuracion_objetos.js) | Object destructuring, property renaming, default parameter values, nested destructuring |
| [02_ModernJS/src/bases/07_destructuracion_arreglos.js](02_ModernJS/src/bases/07_destructuracion_arreglos.js) | Array destructuring, skipping elements, `useState`-style `[value, setter]` tuple pattern |
| [02_ModernJS/src/bases/08_import_export_arrayfuncs.js](02_ModernJS/src/bases/08_import_export_arrayfuncs.js) | Default and named ES module exports/imports, `Array.prototype.find` and `filter` |
| [02_ModernJS/src/bases/09_promesas.js](02_ModernJS/src/bases/09_promesas.js) | Asynchronous `Promise` creation, `setTimeout`, `.then()`, `.catch()`, `.finally()` |
| [02_ModernJS/src/bases/10_fetchAPI.js](02_ModernJS/src/bases/10_fetchAPI.js) | Browser `fetch()` against Giphy's random GIF API, chained promises, DOM image creation |
| [02_ModernJS/src/bases/11_async_await.js](02_ModernJS/src/bases/11_async_await.js) | `async`/`await` syntax and `try`/`catch` error handling over `fetch()` |
| [02_ModernJS/src/bases/12_operador_ternario.js](02_ModernJS/src/bases/12_operador_ternario.js) | Conditional ternary operator and `&&` short-circuit evaluation |
| [03_CounterApp/src/PrimeraApp.js](03_CounterApp/src/PrimeraApp.js) | Functional component, JSX fragments (`<>...</>`), prop destructuring, `PropTypes.string.isRequired`, `defaultProps` |
| [03_CounterApp/src/CounterApp.js](03_CounterApp/src/CounterApp.js) | `useState` hook (`[counter, setCounter]`), functional state updater `(c) => c + 1`, click handlers (`+`, `Reset`, `-`), `PropTypes.number.isRequired` |
| [03_CounterApp/src/tests/](03_CounterApp/src/tests) | Jest `describe`/`test`/`expect`, `toBe` vs. `toEqual`, async promise tests (`done` & `async`/`await`), component rendering tests |

## Architecture

Because the repository was archived after Module 3, all implemented code runs client-side (no Express API or MongoDB layer is present). The diagram below reflects the actual modules, component state flow, and test harness in the codebase:

```mermaid
flowchart LR
    subgraph M1["01_IntroReact (Static HTML)"]
        HTML["index.html<br/>React 16 + Babel CDN"] --> DOM1["DOM #root"]
    end

    subgraph M2["02_ModernJS (CRA Sandbox)"]
        BASES["src/bases/01..12<br/>ES6+ scripts"] --> HEROES["src/data/heroes.js"]
        BASES --> GIPHY["Giphy Random GIF API<br/>(fetch / async-await)"]
    end

    subgraph M3["03_CounterApp (React 18 + Jest)"]
        IDX["src/index.js<br/>createRoot(#root)"] --> PA["PrimeraApp<br/>PropTypes + defaultProps"]
        IDX -. "commented toggle" .-> CA["CounterApp<br/>useState(value)"]
        CA --> BTN["Click handlers<br/>+ / Reset / -"]
        BTN --> CA
        TESTS["src/tests/*.test.js<br/>Jest + Testing Library"] --> PA
        TESTS --> BASEMOD["src/base/* + src/data/heroes.js"]
    end
```

| Part | Role in `03_CounterApp` |
|---|---|
| `src/index.js` | Mounts the root React 18 tree via `createRoot(document.getElementById('root'))` (keeps React `< 18` `ReactDOM.render` in comments for comparison). |
| `src/PrimeraApp.js` | Stateless functional component displaying a required `saludo` heading, an array, a formatted JSON object, and a default `subtitulo`. |
| `src/CounterApp.js` | Stateful functional component managing a numeric counter initialized from the required `value` prop via `useState`. |
| `src/base/` & `src/tests/` | Exported copies of 7 Modern JS modules paired with 8 Jest test files and `src/setupTests.js`. |

## Tech stack

| Layer | Technology |
|---|---|
| Language | JavaScript (ES6+) |
| UI library | React 18 (`react`, `react-dom` in `02_ModernJS` and `03_CounterApp`; React 16 CDN in `01_IntroReact`) |
| Tooling & bundling | Create React App (`react-scripts` 5.0.0), Babel Standalone 6 (`01_IntroReact`) |
| Prop validation | `prop-types` |
| Testing | Jest (bundled with `react-scripts`), `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event` |
| External API (demo scripts) | Giphy Random GIF REST API |

## Getting started

### Prerequisites

- A modern web browser (sufficient for `01_IntroReact`).
- [Node.js](https://nodejs.org/) (v16 or v18 recommended for `react-scripts` 5.0.0) and npm.

### Module 1: Intro React (CDN)

Open `01_IntroReact/index.html` directly in your browser (requires internet access to load React 16 and Babel Standalone from unpkg).

### Module 2: Modern JS sandbox

```bash
cd 02_ModernJS
npm install
npm start
```

`src/index.js` logs `"JavaScript Moderno"` by default. To execute a specific exercise in the browser console, import or paste the desired file from `02_ModernJS/src/bases/` into `02_ModernJS/src/index.js`.

### Module 3: CounterApp

```bash
cd 03_CounterApp
npm install
npm start
```

> If npm reports peer-dependency conflicts on newer Node/npm versions, run `npm install --legacy-peer-deps` (same command on Windows PowerShell and macOS/Linux).

By default, `03_CounterApp/src/index.js` renders `<PrimeraApp saludo="Hola, soy Edgar" />`. To view the interactive counter, swap the commented `root.render(...)` call in [03_CounterApp/src/index.js](03_CounterApp/src/index.js) to `<CounterApp value={1} />`.

## Testing

Unit tests live in `03_CounterApp/src/tests/` and run with Create React App's Jest runner:

```bash
cd 03_CounterApp
npm test
```

The 8 test files (`demo.test.js`, `02_template_string.test.js`, `05_funciones.test.js`, `07_destructuracion_arreglos.test.js`, `08_import_export_arrayfuncs.test.js`, `09_promesas.test.js`, `11_async_await.test.js`, and `PrimeraApp.test.js`) cover equality matchers (`toBe` vs. `toEqual`), array/object helpers, resolved and rejected promises, and component rendering.

Archived-state caveats in the existing test files:
- `src/tests/11_async_await.test.js` has a stray syntax character (`p`) at the end of line 6 and makes a live HTTP request to Giphy.
- `src/tests/PrimeraApp.test.js` imports `enzyme` (not listed in `package.json`) while invoking `render` from `@testing-library/react` (whose import is commented out), reflecting an unfinished switch between Testing Library and Enzyme.

## Study notes

Key React and testing notes preserved from the original study log:

- **Component**: A reusable, encapsulated unit of UI that may hold its own state.
- **Props**: Read-only inputs passed from parent components to child components.
- **State**: Reactive component data that triggers a re-render when updated.
- **Hook**: A function following the `use*` convention (such as `useState`) that lets functional components tap into React features.
- **Router**: Client-side navigation between views without full-page reloads.
- **Unit vs. integration tests**: Unit tests isolate small pieces of logic; integration tests verify how multiple parts behave together.
- **AAA pattern**: Structure each test as **Arrange** (set up inputs and imports), **Act** (invoke functions or user events), and **Assert** (verify expected outputs).

Reference docs used during practice: [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) · [MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) · [MDN Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) · [React Roadmap](https://roadmap.sh/react) · [Create React App](https://create-react-app.dev/docs/getting-started/) · [Jest](https://jestjs.io/).

## Project structure

```text
React_Hooks_MERN/
├── 01_IntroReact/
│   └── index.html                  # Standalone React 16 + Babel CDN demo
├── 02_ModernJS/
│   ├── package.json                # CRA workspace config (React 18, react-scripts 5)
│   └── src/
│       ├── index.js                # Sandbox entry point
│       ├── bases/                  # 12 ES6+ practice scripts (variables to ternary)
│       └── data/heroes.js          # Sample DC/Marvel heroes dataset
├── 03_CounterApp/
│   ├── package.json                # CRA workspace config with Testing Library
│   └── src/
│       ├── index.js                # React 18 createRoot entry point
│       ├── index.css               # Dark theme & button styling
│       ├── PrimeraApp.js           # Functional component with PropTypes & defaultProps
│       ├── CounterApp.js           # Stateful counter component using useState
│       ├── README.md               # CounterApp exercise specification
│       ├── setupTests.js           # Jest DOM matchers setup
│       ├── base/                   # Exported JS modules under test (7 files)
│       ├── data/heroes.js          # Hero fixture data for unit tests
│       └── tests/                  # Jest unit & component test suites (8 files)
├── LICENSE                         # MIT license
└── README.md                       # Project documentation
```

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
