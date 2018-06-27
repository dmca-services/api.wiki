# Registers a new dmca.com user and returns XML string of badge embed codes 

## Syntax
public string GetRegisteredBadges(string FirstName, string LastName, string Email, string CompanyName)

## Parameters
* FirstName type: string
* LastName type: string
* Email type: string
* CompanyName type: string

## Remarks
* Requires JSON formatted Request Body
* Requests should be made with the following request headers - Content-type: application/json; charset=utf-8
* Requires a valid & unique email address.
* Confirmation email with login instructions & password will be sent to addressee
* HTTPS is required for this operation
* Max 100 executions per day (email devops@dmca.com to have limit increased)

## HTTP Method: POST

## Example:
* URL: https://www.dmca.com/rest/RegisterNewAccount
* Request Headers: Content-type: application/json; charset=utf-8
* Request Body: {"FirstName":"John","LastName":"Doe","CompanyName":"ACME","Email":"Joasdasd122312@gmail.com"}
