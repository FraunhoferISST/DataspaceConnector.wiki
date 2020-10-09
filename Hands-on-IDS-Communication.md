## Hands-on IDS Communication

To interact with the running application, the provided [endpoints](#backend-api) at the Swagger UI can be used. In the following, it is explained how to provide data with a connector (from internal and external database) and how to consume this from another one.

First of all, the connector provides an endpoint for requesting its self-description. 
The self-description is returned as JSON-LD string and contains several information about the running connector instance. This includes e.g. the title, the maintainer, the Information Model version, and the resource catalog.

![Selfservice Endpoints](images/selfservice.PNG)

### Providing Data

For adding resources to the running connector as data provider, have a look at the following steps.

**Step 1: Register Data Resources to the Connector**

The endpoint `POST /admin/api/resources/resource` can be used for registering resources at the connector. This can be done by providing some important information as metadata in JSON format. An example will be explained in the following.

```
{
  "title": "Sample Resource",
  "description": "This is an example resource containing weather data.",
  "keywords": [
    "weather",
    "data",
    "sample"
  ],
  "owner": "https://openweathermap.org/",
  "license": "ODbL",
  "version": "1.0"
}
```

The values `title`, `description`, `keywords`, `owner`, `license`, and `version` describe the data resource and will be used to fill in the IDS Information Model attributes for IDS communication with a connector as data consumer.

If the resource was successfully registered, the endpoint will respond with the uuid of the created data resource.
The endpoints `PUT`, `GET`, and `DELETE` `/{resource-id}` provide standard CRUD functions to read, update, and delete the metadata, respectively the data resource.

As a resource contains the metadata of a raw data string, it can contain several representations that are used to setup a connection to the internal database or an external backend system.
By default, each resource must have at least one representation. Further details will be explained in Step 3.
A representation can be added by using the endpoint `POST /admin/api/resources/representation`. See this example:

```
{
  "type": "json",
  "byteSize": 105,
  "sourceType": "http-get",
  "source": {
    "url": "https://samples.openweathermap.org/data/2.5/weather?lat=35&lon=139&appid=439d4b804bc8187953eb36d2a8c26a02",
    "username": "-",
    "password": "-",
    "system": "Open Weather Map API"
  }
}
```

The attributes `type` and `byteSize` give detailed information about the data source. The `sourceType` and `source`
contain details for the data providing connector how to retrieve the data from connected backend systems or existing APIs (as Open Weather in the example).

As for the resources, several endpoints provide CRUD operations for representations.

![Resource Handling Endpoints](images/metadata.PNG)

Further endpoints as `PUT` and `GET` `/contract` can be used to add and update the usage policy of a resource without having to update the whole metadata model.
Since the IDS policy language is rather complicated and it is not trivial to create a valid policy by hand, endpoints are provided to obtain example policies (`POST /example/usage-policy`) 
or to validate created strings (`POST /example/policy-pattern`).

**Step 2: Add Data to the Internal Database**

For adding plain data to the registered resource, take the returned uuid and upload a string with `PUT /{resource-id}/data`.
With `GET`, the same endpoint can be used to request the data (hint: always the first representation will be loaded). The endpoint
`/{resource-id}/{representation-id}/data` can be used to request a specific representation of a resource, if multiple have been created.

![Backend Data Handling Endpoints](images/backend.PNG)

**Step 3: Add Data from an External Database**

To distinguish between internally and externally linked data, the resource representation provides the attributes `source` and `sourceType`. 
Based on the `sourceType`, the connector knows how to retrieve the data string on a data request. If it is set to `local`, the data will be loaded from the internal H2 database.
Currently, the connector can further establish a connection with `http-get`, `https-get`, and `http-get` with basic authentication. 
To setup url, username, and password, the `source` class provides appropriate attributes.

In case an external REST API should be connected and this API usually expects query parameters from the user, e.g. to retrieve the raw data in various formats, multiple representations can be created for one resource. 
Each representation can then be connected to one specified http request or database query with fix parameters. 
For this purpose, the connector provides CRUD operations for `/representation`, which essentially correspond to those of a resource.

**While the connector has the ability to store data resources internally, it never duplicates data connected by external systems into its internal memory. Instead, the data is only forwarded when a request is received. In addition, the backend connection credentials are never passed on to another connector, but are only used for internal data handling.**

To build up a connection to a custom database endpoint, e.g. without using http REST, the method `OfferedResourceServiceImpl.getDataString()` and linked methods should be modified accordingly.

### Consuming Data

For requesting data and metadata as a data consumer, two endpoints are provided. A description request is used for requesting the metadata and an artifact request is used for requesting the raw data.

![Connector Communication Endpoints](images/connector.PNG)

**Step 1: Request a connector's self-description**

For sending a POST request, two parameters have to be set: the recipient and the requested element.
As, in a first step, the data consumer only wants to read the self-description to get a list of resources, the requested element needs to be left empty.

If the request is successful, the response body will contain a DescriptionResponseMessage as *header* and the data provider's self-description as *payload*.
The value `ids:offeredResource` at `ids:catalog` provides a list of all available resources that are offered by the data provider. This does **not** contain the raw data. 

The uri at e.g. `"@type":"ids:Resource", "@id":"https://w3id.org/idsa/autogen/resource/a3d79eb3-328b-408e-b1b5-93c0459d98c4"` is needed for further requests.

![Description Request](images/description.PNG)

**Step 2: Request metadata**

To request the metadata of a specific data resource, use the same description request endpoint and put the resource's uri as requested element. 

If the request is successful, the response body will contain a DescriptionResponseMessage as *header* and the data resource's metadata as *payload*.
It will be deserialized and the metadata stored into the internal H2 database. 
If the DAT token within the RequestMessage was not valid, the requested element could not be found, a policy restriction was detected, or any other error arrived, the response body will contain a RejectionMessage as *header* and the RejectionReason as *payload*.

Next to the printed response, a uuid as validation key is provided. 
This one is indispensable for requesting the data, as the provider should always first read the metadata and the included policy as contract offer before receiving the actual data.

**Step 3: Request data**

As explained before, a single resource can contain multiple representations. Therefore, the data consumer needs to check all available artifacts in the requested metadata and choose one for the data request.

The artifact request endpoint provides similar parameters as the description request endpoint. Next to the recipient, the requested artifact, and the validation key of the description response have to be set.

Similar to step 2, if the request is successful, the response body will contain an ArtifactResponseMessage as *header* and the data resource's data as *payload*. 
This response, as well, will be deserialized and the data stored into the internal H2 database, next to the corresponding metadata. If the resource was saved successfully, you will get the uuid of it as response. 
If the DAT token within the RequestMessage was not valid, the requested element could not be found, a policy restriction was detected, or any other error arrived, the response body will contain a RejectionMessage as *header* and the RejectionReason as *payload*.

![Artifact Request](images/artifact.PNG)

### IDS Broker Communication

For communication with an IDS broker, four endpoints are provided. 
- `/register` and `/update`: sends a ConnectorUpdateMessage with the connector's self-description as payload
- `/unregister`: sends a ConnectorUnavailableMessage
- `/query`: sends a QueryMessage with a SPARQL command as payload

![Broker Communication Endpoints](images/brokercommunication.PNG)

### Usage Control

Since *Version 2.0*, the Dataspace Connector supports usage policies following the [ODRL](https://www.w3.org/TR/odrl-model/#policy) standard. 
Since *Version 3.1.0*, the implemented ODRL model is replaced by the IDS specific policy language.  
Using this, the connctor does not support all specified attributes, but the ones to handle eight selected patterns. 

Example policies for each of them can be found by using the endpoint `POST /example/usage-policy` and at the `Snippets` of this project.
- **Provide Access**: provides data usage without any restrictions
- **Prohibit Access**: prohibits the data usage
- **Usage During Interval**: provides data usage within a specified time interval (start + end date)
- **N Times Usage**: allows data usage for n times
- **Duration Usage**: allows data usage for a specified time period (xsd:duration)
- **Usage Until Deletion**: allows data usage within a specified time interval with the restriction to delete it at a specified time stamp (xsd:datetime)
- **Usage Logging**: allows data usage if logged to the Clearing House _(message to Clearing House not implemented yet)_
- **Usage Notification**: allows data usage with notification message (notification endpoint URI) _(notification handling not implemented yet)_

_For the old patterns in previous versions, please have a look at the corresponding README._

The usage policy is added to the metadata of a resource. 
The classes at `src/main/java/de/fraunhofer/isst/dataspaceconnector/services/usagecontrol` read, classify, verify, and enforce the policies at runtime.
There are three points in time when the policies are checked. We distinguish between the provider side and the consumer side.

**Policy Check at Data Provider**

When the data provider receives an ArtifactRequestMessage from an external connector, the ArtifactMessageHandler checks the pattern of the policy that was added to the requested resource. 
If the pattern matches one of the following three, an appropriate policy check is performed: PROVIDE_ACCESS, PROHIBIT_ACCESS, or USAGE_DURING_INTERVAL. 

Depending on the specified rules, the access permission will be set to true or false.
If it is true, the data provider returns the data. If not, it will respond with a `RejectionReason.NOT_AUTHORIZED`.

**Policy Check at Data Consumer**

After the requested data and its metadata are saved in the connector's internal database, it can be accessed by using the according endpoint. 
If the user wants to get the data from the data consumer's database, the policies of the requested data resource are checked for policies: USAGE_DURING_INTERVAL, DURATION_USAGE, USAGE_UNTIL_DELETION, USAGE_LOGGING, USAGE_NOTIFICATION, and N_TIMES_USAGE.
The policy is then implemented using the detected pattern. 

As described above, depending on the rule values, the access permission will be set to true or false, and correspondingly, the data is either displayed or not.

On top of that, the `PolicyEnforcement.schedule()` method performs a policy check every minute. If a duty determining the deletion date and time, as in USAGE_UNTIL_DELETION, is detected, usage control is executed.

