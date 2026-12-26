# Loan and claim review portal

A PHP prototype for submitting and reviewing loan applications and claims. The core workflow stores state in MySQL. A separate Verbwire integration explores NFT contract deployment.

## How it works

| Source | Responsibility |
| --- | --- |
| [submit_loan.php](submit_loan.php) | Looks up the applicant and account before processing a loan request. |
| [submit_claim.php](submit_claim.php) | Handles claim submissions. |
| [approve_loan_admin.php](approve_loan_admin.php) | Updates loan and account status to `Disbursed` in the database. |
| [check_status.php](check_status.php) | Provides the application status lookup. |
| [deploy_contract.php](deploy_contract.php) | Uses Guzzle to send a separate contract deployment request to Verbwire. |

## Local setup

Use PHP with MySQLi and Composer. Inspect [composer.json](composer.json) and run `composer install` for Guzzle. The submission handler also references `vendor2/autoload.php`.

Configure `db.php` for an isolated `blockchain` database. The repository does not include a project SQL dump. Recreate the required tables from the handlers or obtain a compatible schema before attempting a full run.

## Walkthrough

Trace a synthetic loan from `submit_loan.php` through the employee and admin approval handlers. Compare the status changes in `loans` and `accounts`. The database label records a workflow decision and provides no proof of a funds transfer.

## External services

Keep mail and contract calls disabled during local review. Replace any embedded credentials with private configuration before integration testing. The application review path does not establish an on-chain audit trail.

## License

This project is licensed under the MIT License.
