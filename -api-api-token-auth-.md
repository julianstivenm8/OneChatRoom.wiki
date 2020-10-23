
Method: POST

Description:

	Get the JSON Web Token Authentication with the credentials provided by the user.

Headers:

Content-Type
application/json


Parameters:

	Body: JSON Data

Data:
{
    email: string, title: Email, required: True
    password: string, title: Password, required: True
}

Example:
{
    "email": "user@example.com",
    "password": "123456"
}


Responses:

Content Type: application/json

Data:
{
    token: string
}


Example:
{
    "token": "eyJ60eXAiOiJKV1QiLCJhbGciOiJIUzI1123.eyJ1c2VyX2lkIjoxLCJ1c3VybmFtZSI6ImFkbWluQGxlb25hcmRvMjQ1LmNvbSIsImV4cCI6MTYwNTE5NDAyMCwiZW1haWwiOiJhZG1pbkBsZW2uYXJkbzI0Ny4jb20iLCJvcmlnX2lhdCI6MTYwMjYwMjA456.vcjlw1DQHPh4J-uEL57PZJrR45ozGma3lM_6HLFw7890"
}


Status Code:

Code
Description
200
Successful response
400
Unable to log in with provided credentials
400
Any field is required




