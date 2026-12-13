<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg?v=2">
  <img src="./assets/header.svg?v=2" width="100%" alt="Felipe Rubel Borges · Senior QA Automation Engineer">
</picture>

Joinville, Brazil &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/feliperubelborges/) &nbsp; · &nbsp; [Email](mailto:felipe.rubel@gmail.com)

<details>
<summary>Em português</summary>

Sou o Felipe. Comecei em QA em 2015, testando sistemas fiscais para desktop e web. Depois vieram os testes de reconhecimento facial em celulares, as APIs e os sistemas que trocam mensagens via Kafka. Hoje lidero testes de ponta a ponta e continuo escrevendo automações.

Uma pergunta que faço quando um teste passa é **“o que a gente acabou de provar?”** No exemplo de recuperação de senha aqui embaixo, o teste confirma que apareceu a mensagem de envio. Pra saber se o e-mail chegou e se o link funciona, eu precisaria ir além da tela.

Também já atuei como Product Owner voluntário e criei uma suíte de testes de API do zero depois de comparar Datadog e Cypress.

</details>

I started in QA in 2015, testing tax software on desktop and web. Since then, I’ve tested facial recognition on mobile devices and traced messages between services using Kafka. Today I lead end-to-end testing and write automation as an **SDET**.

When a test passes, I like to ask **“What did we just prove?”**

Take the password reset example below. The test confirms that the app says it sent an email. I’d still need to check the inbox and follow the link to know whether someone could actually reset their password.

## Three tests from my portfolio

These examples come from coursework and technical assessments.

### [Resetting a password by email or text](https://github.com/FelipeRubelBorges/NinjaOne/blob/main/cypress/e2e/features/forgotPassword.feature) · Cucumber

I wrote separate scenarios for email and SMS, including invalid addresses and phone numbers. The [GitHub Actions workflow](https://github.com/FelipeRubelBorges/NinjaOne/blob/main/.github/workflows/main.yml) saves the Cypress report after a successful run.

### [Adding a label to a GitLab issue](https://github.com/FelipeRubelBorges/Cypress-gitlab/blob/main/cypress/e2e/gui/setLabelOnIssue.cy.js) · Cypress

I create the issue and label through the API. In the browser, I apply the label and check both its name and its color.

### [Adding the same movie twice](https://github.com/FelipeRubelBorges/playwright/blob/main/tests/e2e/movies.spec.js#L28-L39) · Playwright

I put *Resident Evil* in the catalog through the API, then try to add it again through the form. The test checks the exact message the user sees.

## Beyond the code

**Choosing an API testing tool.** I put together a proof of concept comparing Datadog and Cypress. Once our tech lead chose Datadog, I built the team’s API test suite from scratch.

**Working on the product side.** I volunteered as a Product Owner on a university project for web and mobile. I gathered requirements directly from the client, planned the backlog with the developers, tested what we built and trained the people who used it.

<details>
<summary><strong>Tools, education and certifications</strong></summary>

I write tests in JavaScript, TypeScript and Java with Playwright, Cypress and Selenium. I also use Postman and Bruno to explore APIs, SQL to check data, and Dynatrace and Datadog to investigate failures. I’ve worked on pipelines with Jenkins, GitHub Actions and GitLab CI/CD.

I speak Portuguese, English and Spanish.

- MBA in Leadership, Team Management and Productivity · PUCRS
- BSc in Information Systems · Católica de Santa Catarina
- CTFL and CTFL-AT · BSTQB

</details>
