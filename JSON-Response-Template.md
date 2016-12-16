# Standard Response
Every response made by the server to the client should include a meaningful response status code, a json package, and a correct mime-type.

## Response Codes
Along with the standard json payload, each api endpoint should have a meaningful HTTP response code. In general 200 should be reserved for successful calls only, 404 should mean a resource was not found, and 500 means an error occurred.

### Guidelines
- 2XX indicates a success
- 4XX indicates an error the user or client made
- 5XX indicates an error the server made

Please visit this [tutorial](http://www.restapitutorial.com/httpstatuscodes.html) for more information about picking a correct status code for different situations.

## Basic Format
```
{
  "payload": {
    // End point specific data that will be sent on success
  }
  "errors": [
    {
      "title": "This is the title of the error message"
      "message": "This is the body of the error message"
      "type": "Type of error" //Error or Warning
    },
    {
      "title": "This is the title of the error message"
      "message": "This is the body of the error message"
      "type": "Type of error" 
    },
    ...
  ]
}
```