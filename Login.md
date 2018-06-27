# Logs you in and returns a token to be used on API requests

## DO NOT PUT YOUR Username and Password in a URL!!!!!! It Only goes in the request body so it's HTTPS protected!!!

## Syntax
public string LoginCTL(string Username, string Password)

## Parameters
* UserName type: string
* Password type: string

## Remarks
* Requires JSON formatted Request Body
* Requests should be made with the following request headers - Content-type: application/json; charset=utf-8
* Requires a valid email address as your username.
* HTTPS is required for this operation
* Max 100 executions per day (email api@dmca.com to have limit increased)


## HTTP Method: POST

## Example:
* URL: https://www.dmca.com/rest/LoginCTL
* Request Headers: Content-type: application/json; charset=utf-8
* Request Body: {"Username":"asdassdasd444@dmca.com","Password":"********"}
* Failure Result: {"d":" ERROR: error logging in "}
