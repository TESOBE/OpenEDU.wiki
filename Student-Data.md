Student level data requires OAuth and all data is encrypted even when returned.

## OAuth

OAuth version: 1.0a
baseURL: https://openedu.tesobe.co.uk/

OAuth end points:

request token: POST /oauth/initiate (plus OAuth header)

## User Login

user login:GET /oauth/authorize?oauth_token=TOKEN

Some dummy users are provided for testing:

	student-id: user-i (with i from 1 to 99)
	password: 123456789

access token: POST /oauth/token (plus OAuth header)

## API end points with the OAuth header:
GET /studentdata

DELETE /studentdata 