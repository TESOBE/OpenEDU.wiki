Student level data requires OAuth and encrypted data is returned by the API.

## OAuth

OAuth version: 1.0a
baseURL: https://openedu.tesobe.co.uk/

OAuth end points:

request token: POST /oauth/initiate (plus OAuth header)

For more detailed information about the OAuth work flow please see https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server

## User Login

GET /oauth/authorize?oauth_token=TOKEN

Some dummy users are provided for testing:

	student-id: user-i (with i from 1 to 99)
	password: 123456789

access token: POST /oauth/token (plus OAuth header)

## API end points with the OAuth header:
GET /studentdata

DELETE /studentdata 

## Decryption of Student Data
See https://github.com/TESOBE/OpenEDU/wiki/Decryption-of-Student-Data