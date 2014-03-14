Student level data requires OAuth and encrypted data is returned by the API.

Using this API a student (or someone who knows student ID and password) can retrieve their own student data into an application they give permissions to. Authentication is done on the OpenEDU server using OAuth (see below). The App and API calls do not see user credentials. 

The data returned is encrypted and must be unlocked using the unlock code (see examples below).

Once the student / guardian has retrieved the data, the application can make a call to delete the data. (but then obviously it won't be available to other applications.)

The data on this server is currently dummy data (randomly created) and may contain inconsistencies! (e.g. mismatched dates / years etc.) But it serves to show the structure. It is also missing some fields that will be available for real data e.g. last name, fore names, DOB, Postcode.

## OAuth

OAuth version: 1.0a
base URL: https://openedu.tesobe.co.uk/

### OAuth consumer

Some dummy OAuth keys are provided for testing:

**key ; secret**  
5PI4IFVXT3UJI54DTWQJZYGUGB1F1RUCQ2FRWQ1D **;** LW5D0IFE2UDEZSG2HQWVOVPW1CXHGNLPLJNY0A10  
0OTSGSRZCGNSBMCCCRQ1AT22V4QZETTBCQ3VOTNE **;** RNHNZHUUIK0BM5OYQI5IR0UTOKEVCQDH4MR2Z4V3  
2ZJ4WORVHHE5SFW0AICILPUWWLQJCM0NEZF5W4PW **;** 4YO3JL33ZEROJHDLWQMJGIYLUNVIDKVEXBJ3BL2H  

### OAuth end points:

#### request token: 
POST /oauth/initiate (plus OAuth header)

For more detailed information about the OAuth work flow please see https://github.com/OpenBankProject/OBP-API/wiki/OAuth-1.0-Server

#### User Login

GET /oauth/authorize?oauth_token=TOKEN

Some dummy users are provided for testing:

**Username;           Password;        Unlockcode;**

ABCED116647369; 1f7VUurc; 1qrMtOmeFCRZ9VXJZILdyg==

ABCED211198479; Gq8rjIoj; dIHCWtDCLJqTFUv6+B+dAA==

ABCED992205564; gqDUqQgp; UOc4fTPDFWIIklK02DIERQ==

ABCED95685438; Y97bOslA; l+TVXLwXiUFibqxENvgCNA==

ABCED932604987; mgGINwNq; HdwbkVlwb7SLsTfAiJXBeA==

ABCED544378999; IoYX7YqP; LasoA15M5MqyzlJALc/ltg==

ABCED71810919; 75K9PZnS; 4W9HaxeVtUHpkvollZ+aOA==

ABCED465168085; X3lH28zR; vMjj0Y6EY3FajcmByzYsfQ==

ABCED438692162; 1n8h7DJj; 6rsTU6XLDgp7mqo720cung==

ABCED817304509; LHCR5jMp; UqmofyHpU4DwwTv8uN6sDQ==

ABCED401127055; 6T3bufTS; lAxkt0g2UKdjavkS7WNAMQ==

ABCED912518097; senMRS3D; X8bnWZO+fgywBwqmSeMxSQ==

ABCED970754448; WT73e5uX; OKk49sM1xcWW5TXrrCCHqg==

ABCED843676087; p8tVTPVv; rcvaZHpnR0/P4NgF+fqBDg==

ABCED817265476; v2BaXi9F; 3EOOYJ2LtaAVXRqmXlP0+A==

ABCED761799292; VJPJzJKT; dkEvbHsB4lacl/uSM4xVyw==

ABCED81520861; G4pgJCZj; mLG3fJ3Byjr11F0UxMPUfw==

ABCED969303099; RSgklqaO; sB0PVAn9VJy3gTLwkHooLA==

ABCED334056220; 1QW3rIqN; r/mLCiPoQefU9gBmW8ghlg==

ABCED48831343; WI1Y2Jmv; dV4MAVpwmAYcYM+CslXKYA==

ABCED272815688; ZMLEGYRj; 4Ngv/bWH+2qa0DM8MgacTg==

ABCED494328897; iGpnJeMs; ySci/6k7Bq/5GrYGaIlG9g==

ABCED1009662; PzXLw8cy; EOijbanSI7KVd8VxfgjJjA==

ABCED567832147; n7r3Eg5b; IjZtjF/PlsUdaatdgxFTPA==


#### access token: 
POST /oauth/token (plus OAuth header)

## API end points with the OAuth header:
GET /studentdata

DELETE /studentdata 

## Decryption of Student Data
See https://github.com/TESOBE/OpenEDU/wiki/Decryption-of-Student-Data

## Encrypted and Decrypted example
To see an example of unencrypted dummy data see: 
https://github.com/TESOBE/OpenEDU/wiki/Student-Data-Encrypted-Decrypted-Example
