# Loan and claim review portal

A PHP prototype for submitting and reviewing loan applications and claims. The core workflow stores state in MySQL. A separate Verbwire integration explores NFT contract deployment.

## Why I built this

I wanted to examine how a request moves from an applicant to a reviewer and how the system records a decision. Loan and claim handling gave me two related examples with different supporting documents. The project also explores a separate question about using an external blockchain service.

## How it works

| Source | Responsibility |
| --- | --- |
| [submit_loan.php](submit_loan.php) | Looks up the applicant and account before processing a loan request. |
| [submit_claim.php](submit_claim.php) | Handles claim submissions. |
| [approve_loan_admin.php](approve_loan_admin.php) | Updates loan and account status to `Disbursed` in the database. |
| [check_status.php](check_status.php) | Provides the application status lookup. |
| [deploy_contract.php](deploy_contract.php) | Uses Guzzle to send a separate contract deployment request to Verbwire. |

## Design decisions and trade-offs

PHP handlers accept application details, associate them with user and account records, and write state to MySQL. The application handlers also move uploaded documents to disk. File storage and database storage can fail independently, so a successful upload alone does not establish a completed application.

The deployment script builds an NFT contract request through Guzzle. A successful request to an external service would still require an explicit association with each application and a way to verify it. The SQL approval path alone cannot provide that guarantee.

## Minimum data contracts to inspect

| Handler | Fields used in the insert |
| --- | --- |
| [Loan submission](submit_loan.php) | `loan_id`, `user_id`, `loan_amount`, `loan_term`, `loan_purpose`, `document_hash` |
| [Claim submission](submit_claim.php) | `claim_id`, `user_id`, `claim_amount`, `claim_reason`, `document` |

These fields are a reading guide. They do not cover every lookup, key, default or approval table needed to reconstruct the database.

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/Blockchain-Project.git
cd Blockchain-Project
```

### 2. Prepare the runtime

Use PHP with MySQLi and Composer. Inspect [composer.json](composer.json) and run `composer install` for Guzzle. The submission handler also references `vendor2/autoload.php`.

Configure `db.php` for an isolated `blockchain` database. The repository does not include a project SQL dump. Recreate the required tables from the handlers or obtain a compatible schema before attempting a full run.

### 3. Configure the demo

For a source-only check, install PHP CLI and run the following without contacting external services.

```sh
php -m
php -l submit_loan.php
php -l submit_claim.php
php -l approve_loan_admin.php
composer validate
```

For an isolated application demo, enable MySQLi, provision a restricted database user, restore a compatible schema and review the upload directories. Disable outbound integrations and use only synthetic documents. Once those prerequisites are satisfied, use `php -S 127.0.0.1:8000` and visit `/index.php`.

## Walkthrough

Trace a synthetic loan from `submit_loan.php` through the employee and admin approval handlers. Compare the status changes in `loans` and `accounts`. The database label records a workflow decision and provides no proof of a funds transfer.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| Syntax check | Use the commands below before configuring a database. PHP lint does not execute application logic. |
| Schema review | Compare the bound columns in the loan and claim inserts with your disposable schema. |
| Approval consistency | Inspect both updates in `approve_loan_admin.php`. A status change should leave the application and account in agreement. |

## What I would improve next

Start with versioned schema migrations and explicit foreign keys. Then add transaction boundaries around status changes, isolate document storage outside the public directory and model permitted state transitions for each reviewer role. I would evaluate external verification separately after the core workflow is reproducible.

## External services

Keep mail and contract calls disabled during local review. Replace any embedded credentials with private configuration before integration testing. The application review path does not establish an on-chain audit trail.

## License

This project is licensed under the MIT License.
