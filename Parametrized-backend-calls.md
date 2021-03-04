The Dataspace Connector supports the usage of custom headers, query parameters and path variables when fetching data 
from backend systems. Therefore, it is possible for a data consumer to specify them when sending an 
ArtifactRequestMessage. 

## Provider

An additional field *endpointDocumentation* of type URI has been added to the class *ResourceMetadata*. Thus, when 
registering a resource, a data provider can now add a link pointing to the API documentation for the referenced backend. 
In that documentation the path variables, query parameters and headers expected or supported by the backend API should 
be described, if any.

A few things have to be considered when defining the URL of the backend:

* If the data consumer should be able to choose query parameters (i.e. if the API documentation lists any), 
no query parameters must be present in the initial URL. All query parameters must then be chosen solely by the data 
consumer.
    - Allowed: `http://example-backend.com`
    - Not allowed: `http://example-backend.com?param=value`  
* If the backend URL contains path variables, they have to be enclosed by curly brackets. The name between the curly 
brackets must match the variable name from the API documentation, as the data consumer will specify the value using 
that name. 
    - Example: `http://example-backend.com/{pathVariable1}/{pathVariable2}`

To test the backend call with headers, query parameters and/or path variables, the resource data can now be queried 
using an optional request body under ```POST /admin/api/resources/{resourceId}/data```. Find more detailed information 
on the request body in the chapter below.

## Consumer

After requesting a resource's metadata, a data consumer can now follow the link to the documentation, decide which 
headers, query parameters and path variables they have to and want to use and then specify them in the request body when 
requesting the artifact. The request body should look as follows:

	{
	  "headers": {
	    "key1": "value1",
	    "key2": "value2"
	  },
	  "params": {
	    "key1": "value1",
	    "key2": "value2"
	  },
	  "pathVariables": {
	    "key1": "value1",
	    "key2": "value2"
	  }
	}

Note that the request body is optional and can be omitted all together if no headers, query parameters and path 
variables should be supplied. It is also possible to partly omit the request body, i.e. the following will also work:

	{
	  "params": {
	    "key": "value"
	  }
	}