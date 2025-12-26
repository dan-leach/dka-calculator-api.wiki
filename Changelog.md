All notable changes to the BSPED Paediatric DKA Calculator API codebase will be documented in this file.

See also:

- [Client changelog](https://github.com/dan-leach/dka-calculator/wiki/Changelog)
- [ICP changelog](https://github.com/dan-leach/dka-calculator/wiki/Integrated-Care-Pathway-(ICP)-Changelog)
- [Contributors](https://github.com/dan-leach/dka-calculator/wiki/Contributors) to the project.

## [v1.7] - 2025-12-26 14:15
https://github.com/dan-leach/dka-calculator-api/pull/7

### Added
- Enabled auto setting development mode based on environment variables
- Added centre filter query parameter to decryption request
- Added imdDecline, ethnicGroup and ethnicSubgroup to retrospective audit dataset
- Improved decrypt data structure by expanding decrypted object data into columns
- Improved decrypted export by producing streamlined data export with technical fields removed, test data removed, deduplication completed
- Added auditRoute field to retrospective audit dataset to allow monitoring of audit workflow use
- Added retrospectiveAudit field to calculate table to easily identify episodes with completed audit data

## [v1.6] - 2025-12-21 13:30
https://github.com/dan-leach/dka-calculator-api/pull/6

### Added
- Routes to enable adding retrospective episodes, adding patient hashes to existing episodes, checking retrospective audit status

## [v1.5] - 2025-06-19 14:30
https://github.com/dan-leach/dka-calculator-api/pull/5

### Added
- Config property: URL to new ICP changelog on the wiki

## [v1.4] - 2025-04-29 16:02
https://github.com/dan-leach/dka-calculator-api/pull/4

### Changed
- Added 'return false' to catch block if audit ID not found on /update route. Avoids unable to set headers after response sent error (server error, had no impact on users).

## [v1.3] - 2025-03-28 00:30
https://github.com/dan-leach/dka-calculator-api/pull/3

### Removed

- Changelog moved to wiki

### Changed

- Readme now redirects to wiki
- Version variables and last updated date moved from config to environment variables

## [v1.2] - 2025-03-11 16:15

### Changed

- More details logged for calculate route errors to help investigate source of requests not meeting diagnostic criteria for DKA
- Config now includes lastUpdated value to support UKCA label on client-side

## [v1.1] - 2025-02-27 13:45

### Added

- Error handling module including notifications to admin email
- Encryption of audit data stored in database

## [v1.0] - 2025-02-19 11:30

Initial version of the API as a separate Express.js application.

Previous versions of the DKA Calculator performed calculations in the browser and passed audit data to via a PHP API which was part of the client repository.
