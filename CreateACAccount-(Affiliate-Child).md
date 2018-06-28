# Creates a new affiliate / child account and returns the new child account id

## Syntax
public string CreateACAccount(string Username, string Password, string FirstName, string LastName, string ClientEmail, string CompanyName, string AffiliateToken)

## Parameters
* Username type: string
* Password type: string
* FirstName type: string
* LastName type: string
* ClientEmail type: string
* CompanyName type: string
* AffiliateToken type: string

## Remarks
* Requires JSON formatted Request Body
* Requires a valid & unique email address.
* Confirmation email with login instructions & password will be sent to affiliate address for confirmation
* HTTPS is required for this operation
* Max 100 executions per day (email api@dmca.com to have limit increased)

## HTTP Method: POST

## Example:
* URL: https://api.dmca.com/CreateACAccount
* Request Body: {
"Username":"youraccount@dmca.com"
,"Password":"**************"
,"FirstName":"John"
,"LastName":"Doe"
,"ClientEmail":"yourclient@clientdomain.com"
,"CompanyName":"clients acme co"
,"AffiliateToken":"aff5634test"
}
