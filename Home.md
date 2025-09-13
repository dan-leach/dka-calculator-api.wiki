# BSPED Paediatric DKA Calculator API

A Express.js API calculating treatment parameters for the management of paediatric diabetes in line with MSF guidance

This API is designed to be used with MSF Diabetes Calculator Client, see repository <https://github.com/dan-leach/msf-diabetes>.

## API

The API is served from `https://api.msf.dka-calculator.co.uk/`. The various functions of the API include validating and performing calculations on the input variables, generating unique episode IDs, inserting audit variables into the SQL database and returning the calculations and episode IDs to the client.

The API is tested with each update. The testing schema can be found in `tests.json`. [Run tests via Postman here (TBC)]().

### API routes

TBC