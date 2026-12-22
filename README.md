# saucedemo_cy

Cypress end-to-end tests for the login page of [SauceDemo](https://www.saucedemo.com).

## Setup

Requires Node.js (14, 16 or 18+ for the locked Cypress 12.6.0).

```bash
git clone https://github.com/wpbucaoto/saucedemo_cy.git
cd saucedemo_cy
npm ci
```

## Run

```bash
npx cypress run     # headless
npx cypress open    # interactive
```

## Tests

In `cypress/e2e/frontend.cy.js`:

| User | Expected result |
|---|---|
| `standard_user` | Logs in and reaches `/inventory.html` |
| `locked_out_user` | Login is blocked and an error message is visible |

## Structure

| Path | Contents |
|---|---|
| `cypress/e2e/` | Test specs |
| `cypress/fixtures/login.json` | Demo account credentials |
| `cypress/support/commands.js` | Custom commands: `cy.login(user)`, `cy.getBySelector(attribute, value)` |
| `cypress/pages/LoginPage.js` | Login page object (imported by the spec, not yet used) |
| `cypress.config.js` | Base URL and Cypress settings |
