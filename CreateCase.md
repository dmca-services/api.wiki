# Creates a Takedown case to be processed by DMCA.com

## Syntax
string CreateCase(string subject, string description, string status, string CopiedFromUrl, string InfringingUrl, string InfringingSiteIp)

## Parameters
* subject type: string
* description type: string
* status type: string
* copiedFromUrl type: string
* infringingUrl type: string
* infringingSiteIp type: string

## Returns CASE_ID

## Remarks
* Requires JSON formatted Request Body
* Requests should be made with the following request headers - Content-type: application/json; charset=utf-8
* Requires a valid auth Token in request header (from /login method)
* HTTPS is required for this operation
* Max 100 executions per day (email devops@dmca.com to have limit increased)

## HTTP Method: POST

## Example:
* URL: https://www.dmca.com/rest/CreateCase
* Request Headers: 
Content-type: application/json; charset=utf-8
Token: tY/OKSp9g002k/xh9TWltgD2ZiFvOwfaYmOJBoVr9gg0APxr0eSkSOfwygg6
* Request Body: {"subject":"test api case", "description":"Test api description", "status":"Test api status","copiedFromUrl":"test api from url","infringingUrl":"test api infcringing url",infringingSiteIp":"test infringing site ip api"}

