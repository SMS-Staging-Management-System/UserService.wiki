## Creating a New Account
To create a new account we need to make an API call to an endpoint on the Cognito servers through Postman.  We will use the following endpoint:

### https://t4o3pxu8dj.execute-api.us-west-2.amazonaws.com/dev/cognito/users

We then will set the JSON body as follows:
`{
	"email": "email@gmail.com"
}`

Make sure the the request method is set to POST like below:
