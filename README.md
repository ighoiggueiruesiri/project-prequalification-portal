# Project Prequalification Portal

A web portal that helps clients shortlist contractors for construction projects. Clients post projects and tenders, contractors answer a structured prequalification questionnaire, and the system **scores each contractor automatically** so clients can compare them fairly.

It is the software side of my M.Sc. research, published as *Predictive Classifier Model for Project Prequalification* (American Journal of Computer Science and Application, 2021).

## Three roles

| Role | Can do |
|---|---|
| **Client** | Register, post projects and tenders, view contractor results, message admin |
| **Contractor** | Register, browse projects and tenders, take the prequalification, see results and inbox |
| **Admin** | Manage clients, contractors, projects, tenders and prequalifications; reply to messages |

## Prequalification scoring

Contractors answer 10 weighted questions covering financial and organisational strength, such as audited accounts, banking arrangements, outstanding obligations, debt-to-assets ratio and credit rating. Each answer is scored, the total is converted to a percentage, and the result is stored against the project. A contractor can attempt each project's prequalification only once.

## Also included

- Visitor activity log
- Password reset
- Contact form and internal messaging

## Stack

PHP · PDO · MySQL · Bootstrap 5 · JavaScript

## Run it locally

1. Copy the project into your PHP server's web root (e.g. XAMPP `htdocs`).
2. Set the database details in `connection.php`.
3. Open `create_tables.php` once in the browser to create the tables.
4. Open `index.php`.

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
