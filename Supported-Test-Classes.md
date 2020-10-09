1. **SelfDescriptionTest**: 
This class tests whether the connector returns a valid self-description. A mock call is made to its self-description endpoint to check whether the response can be parsed to an Information Model connector object. This is done once without resources and once with resources to see whether available resources are added to the self-description correctly.

2. **RequestDescriptionTest**: 
This class tests whether the connector can request descriptions (self or artifact descriptions) from another connector. A mock call is made to its endpoint for initiating a description request. The response that would be returned by another connector is mocked. The test case requesting an artifact description verifies that a respective entry has been added to the database.

3. **RequestArtifactTest**: 
This class tests whether the connector can request artifacts from other connectors. A mock call is made to its endpoint for initiating an artifact request. The response that would be returned by another connector is mocked. The test case then verifies that the data was added to the respective resource correctly.

4. **DescriptionRequestMessageHandlingTest**: 
This class tests whether the connector can handle incoming DescriptionRequestMessages correctly. A mock call is made to its endpoint for IDS messages, sending a DescriptionRequestMessage. This is done for requesting the connector's self-description as well as an artifact description (once with an invalid requestedArtifact). The response returned by the connector is checked for correct message type (DescriptionResponseMessage, RejectionMessage) and payload.

5. **ArtifactRequestMessageHandlingTest**: 
This class tests whether the connector can handle incoming ArtifactRequestMessages correctly. A mock call is made to its endpoint for IDS messages, sending an ArtifactRequestMessage, once with a valid and once with an invalid requestedArtifact. The response returned by the connector is checked for correct message type (ArtifactResponseMessage, RejectionMessage) and payload. The PolicyHandler is mocked in these test cases. 