# Usage Control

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

## Policy Check at Data Provider

When the data provider receives an ArtifactRequestMessage from an external connector, the ArtifactMessageHandler checks the pattern of the policy that was added to the requested resource. 
If the pattern matches one of the following three, an appropriate policy check is performed: PROVIDE_ACCESS, PROHIBIT_ACCESS, or USAGE_DURING_INTERVAL. 

Depending on the specified rules, the access permission will be set to true or false.
If it is true, the data provider returns the data. If not, it will respond with a `RejectionReason.NOT_AUTHORIZED`.

## Policy Check at Data Consumer

After the requested data and its metadata are saved in the connector's internal database, it can be accessed by using the according endpoint. 
If the user wants to get the data from the data consumer's database, the policies of the requested data resource are checked for policies: USAGE_DURING_INTERVAL, DURATION_USAGE, USAGE_UNTIL_DELETION, USAGE_LOGGING, USAGE_NOTIFICATION, and N_TIMES_USAGE.
The policy is then implemented using the detected pattern. 

As described above, depending on the rule values, the access permission will be set to true or false, and correspondingly, the data is either displayed or not.

On top of that, the `PolicyEnforcement.schedule()` method performs a policy check every minute. If a duty determining the deletion date and time, as in USAGE_UNTIL_DELETION, is detected, usage control is executed.

