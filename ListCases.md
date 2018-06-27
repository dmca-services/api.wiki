# Returns a list of cases associated with the account

## Syntax
public string ListCases()

## Remarks
* Requires JSON formatted Request Body
* Requests should be made with the following request headers - Content-type: application/json; charset=utf-8
* Requires a valid Token in request header
* HTTPS is required for this operation
* Max 100 executions per day (email devops@dmca.com to have limit increased)

## HTTP Method: POST

## Example:
* URL: https://www.dmca.com/rest/ListCases
* Request Headers: Content-type: application/json; charset=utf-8
* Token: tY/OKSp9g002k/xh9TWltgD2ZiFvOwfaYmOJBoVr9gg0APxr0eSkSOf345F5
* Request Body: {}

