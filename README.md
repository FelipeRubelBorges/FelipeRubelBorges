<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header.svg" width="100%" alt="Felipe Rubel Borges · Senior QA Automation Engineer">
</picture>

Joinville, Brazil &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/feliperubelborges/) &nbsp; · &nbsp; [Email](mailto:felipe.rubel@hotmail.com)

<details>
<summary>Em português</summary>

Trabalho com QA desde 2015. Comecei testando sistemas fiscais na Thomson Reuters e hoje, pela Amaris, lidero a validação de ponta a ponta de serviços para carros conectados na Renault.

Imagina que você pediu pelo celular pra ligar o ar-condicionado do carro. A API aceitou o comando, mas o carro ficou sem sinal. **O que deveria aparecer no app?**

É o tipo de pergunta que levo para o pessoal de produto e desenvolvimento. A partir daí, acompanho o caminho do comando, confiro os eventos de retorno e defino com o time o que dá pra simular e o que precisa ser testado no carro.

Logo abaixo, separei três exemplos de código dos meus projetos de estudo e desafios técnicos.

</details>

I started out testing tax software at Thomson Reuters in 2015. These days, I work at **Amaris Consulting**, where I lead end-to-end testing for **Renault’s connected car services**.

Say you tap “Start AC” on your phone. The API accepts the request, but the car goes offline. **What should the app tell you?**

I work through questions like this with product and engineering teams across Brazil, France and China. I trace the command through the services and check what comes back. Then we decide which parts we can simulate and where we need the car itself.

## Three tests I’d show you

A few examples from my coursework and technical assessments.

### [Adding a label to a GitLab issue](https://github.com/FelipeRubelBorges/Cypress-gitlab/blob/main/cypress/e2e/gui/setLabelOnIssue.cy.js) · Cypress

I create the issue and label through the API. In the browser, I apply the label and check both its name and its color.

### [Adding the same movie twice](https://github.com/FelipeRubelBorges/playwright/blob/main/tests/e2e/movies.spec.js#L28-L39) · Playwright

I put *Resident Evil* in the catalog through the API, then try to add it again through the form. The test checks the exact message the user sees.

### [Resetting a password by email or text](https://github.com/FelipeRubelBorges/NinjaOne/blob/main/cypress/e2e/features/forgotPassword.feature) · Cucumber

The email flow ends with a confirmation. The SMS flow asks for a code. I wrote separate scenarios for both paths, including invalid inputs. [GitHub Actions workflow](https://github.com/FelipeRubelBorges/NinjaOne/blob/main/.github/workflows/main.yml).

<details>
<summary><strong>More about my background</strong></summary>

Before Renault, I tested microservices and Kafka integrations for ExxonMobil at Pantheon, worked on a Thomson Reuters project at Vetor IT and tested facial recognition on mobile at TOTVS Labs.

Most of my automation work is in JavaScript, TypeScript and Java. I use Postman and Bruno to explore APIs, SQL to check the data, and Dynatrace and Datadog to trace failures across services.

I’m based in Joinville, Santa Catarina. I speak Portuguese, English and Spanish.

- MBA in Leadership, Team Management and Productivity · PUCRS
- BSc in Information Systems · Católica de Santa Catarina
- CTFL and CTFL-AT · BSTQB

</details>
