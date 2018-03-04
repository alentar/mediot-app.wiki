1. Since the server is on, nodemcu is searching for a client. Client is implemented in mobile app. Its sending following JSON objects to the nodemcu as a HTTP POST request;
 	
`Endpoint:	 localhost:8080/values
	Request type: 	POST
	Type: 		application/JSON
	JSON Object:
{
  "ssid": "<STRING VALUE>",
  "password": “<STRING VALUE>”,
  “url”:”<STRING VALUE>”
}
`

2.If the server accepts or reject the request it will send following to the client application.

`Endpoint:	 localhost:8080/values
	Request type: 	GET
	Type: 		application/JSON
	Status:		202
	JSON Object:
{
  "data": "accepted"
}`
`Endpoint:	 localhost:8080/values
	Request type: 	GET
	Type: 		application/JSON
	Status:		406
	JSON Object:
{
  "data": "notaccepted"
}`













