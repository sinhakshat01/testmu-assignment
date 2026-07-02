# AI Regression Copilot — TestMu AI SDET-1 Assignment

A working Playwright regression framework covering Login, Dashboard/Inventory, and REST API modules. It also contains two optional AI modules:
- **LLM Test Case Generator**
- **Autonomous Failure Explainer**

## Important: tests run without any API key

The core Playwright UI and API tests do **not** need an OpenAI API key.

You can clone/upload this repository and run:

```bash
npm install
npx playwright install chromium
npm test
```

The commands above run the Login, Dashboard, and REST API tests normally.

## Prerequisites

- Node.js 20 or later
- npm
- Internet access (tests use public demo applications)

## Install and run

```bash
npm install
npx playwright install chromium
npm test
```

To view the HTML report after execution:

```bash
npx playwright show-report
```

To run tests in a visible browser:

```bash
npm run test:headed
```

## Test coverage

### UI: Sauce Demo
- Valid login
- Invalid login
- Empty credentials validation
- Inventory page/product count
- Add product to cart
- Product sorting

### API: ReqRes
- GET users: response status and schema checks
- POST user: creation and response validation
- Unknown user: 404 validation

## AI features (optional; API key required only at runtime)

The repository intentionally does **not** include a real API key. This is secure software practice.

The framework still runs fully without a key. The AI scripts only run if you provide your own key locally:

```bash
cp .env.example .env
```

Then set:

```text
OPENAI_API_KEY=your_key_here
```

Run AI test-case generation:

```bash
npm run ai:generate
```

Run the Failure Explainer after creating a Playwright failure log:

```bash
npx playwright test > test-results/failure-output.txt 2>&1
npm run ai:explain
```

## Evidence included without an API key

Example AI output files are included under:
- `reports/generated-test-cases/`
- `reports/failure-analysis/`

They demonstrate the expected structured outputs for reviewers even when no runtime API key is configured.

## Agentic component

The Failure Explainer reads test execution evidence, classifies the likely failure category, generates a root-cause hypothesis, decides whether retry is appropriate, and recommends a next action. It does not automatically edit tests; a human reviews the recommendation.

## AI governance

See `AI_USAGE.md`.

- AI output is treated as a suggestion, not a source of truth.
- Human review is required before changing regression coverage or application/test code.
- `.env` is excluded from Git through `.gitignore`.
- Never commit API keys.

## GitHub website upload

You can upload the extracted project folder through GitHub's **Add file → Upload files** option. Do not upload the ZIP itself and do not create/upload a `.env` file.
