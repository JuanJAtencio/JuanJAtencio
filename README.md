![Juan José Atencio — QA Analyst specializing in banking, fintech and test automation](https://raw.githubusercontent.com/JuanJAtencio/JuanJAtencio/main/assets/qa-header.svg)

**Buenos Aires, Argentina** · [LinkedIn](https://www.linkedin.com/in/juan-atencio-a1610a149/) · [Email](mailto:Atenciojuan@live.com) · Open to QA Analyst and QA Automation roles

I have **2+ years of experience** testing ATM software and fraud prevention systems. I design functional, integration and regression tests, investigate issues and use SQL Server to check transaction records.

## Featured automation projects

### [Bank transfers in ParaBank](https://github.com/JuanJAtencio/cypress-parabank)  [![Cypress E2E](https://github.com/JuanJAtencio/cypress-parabank/actions/workflows/cypress-tests.yml/badge.svg?branch=main)](https://github.com/JuanJAtencio/cypress-parabank/actions/workflows/cypress-tests.yml)

**5 end-to-end tests** · Cypress · JavaScript · GitHub Actions

Does the browser send the amount and account IDs the customer selected? I use `cy.intercept()` to compare the transfer request with the form and check the server response. The suite also covers registration and valid and invalid sign-ins on a public banking demo.

[Test strategy](https://github.com/JuanJAtencio/cypress-parabank/blob/main/docs/test-strategy.md) · [Transfer test](https://github.com/JuanJAtencio/cypress-parabank/blob/main/cypress/e2e/transfer.cy.js) · [Passing run · 5 tests](https://github.com/JuanJAtencio/cypress-parabank/actions/runs/49006743064)

### [Fintech API testing](https://github.com/JuanJAtencio/fintech-api-testing-postman)  [![Newman API](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml/badge.svg?branch=main)](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/workflows/api-tests.yml)

**7 requests · 18 assertions** · Postman · Newman · Node.js

I built a local mock API to test sign-in and transaction history with repeatable data. The collection checks that requests without a token are rejected, user profiles exclude passwords and each movement belongs to the requested user. It also validates credit and debit amounts in Argentine pesos.

[Test strategy](https://github.com/JuanJAtencio/fintech-api-testing-postman/blob/main/docs/test-strategy.md) · [Postman collection](https://github.com/JuanJAtencio/fintech-api-testing-postman/blob/main/collections/fintech-api.postman_collection.json) · [Passing run · 18 assertions](https://github.com/JuanJAtencio/fintech-api-testing-postman/actions/runs/49006673547)

## Tools and experience

| Area | Tools and practices |
| --- | --- |
| Functional QA | Risk-based test design, regression testing, defect reporting, ServiceNow, ALM |
| Data and APIs | SQL Server, Postman, Newman, Bruno |
| Web automation | Cypress, JavaScript, Page Object Model, fixtures |
| Continuous integration | Git, GitHub Actions, JUnit and HTML reports |

**Currently learning** TypeScript and Playwright for browser automation.

**Additional project** · [Python inventory manager](https://github.com/JuanJAtencio/sistema-gestion-productos) — a command-line app for managing products and flagging low stock.
