This document describes how Test Client can be used for calling other services than [X-Road Adapter Example](https://github.com/petkivim/x-road-adapter-example). The implementation of Test Client is based on [XRd4J](https://github.com/petkivim/xrd4j) library.

The default implementation calls X-Road Adapter Example's ```HelloService``` service using a random String, which size can be configured, as a parameter. The String can be placed in the message body and/or message attachment, and the same String is used in all the requests in a single execution. Calling some other service requires changes in the following classes:

* ```com.pkrete.xrd4j.tools.test_client.request.RequestFactory``` : class that generates clients based on the config file
* ```com.pkrete.xrd4j.tools.test_client.serializer.HelloServiceRequestSerializer``` : class that serializes SOAP requests

#### RequestFactory

The default implementation's lines 55-70 look like this:

```
// Create a new service request which request data type is String
ServiceRequest<String> request = new ServiceRequest<String>(consumer, producer, MessageHelper.generateId());
request.setUserId("tester");
// Set request data - (String) data variable contains a random String
request.setRequestData(data);

// clientArr[5] holds the attachment size property - add a random String attachment if the value is greater than 0
if (!clientArr[5].equals("0")) {
  // Generate a random String
  String attachmentData = ApplicationHelper.getRandomString(Integer.parseInt(clientArr[5]));
  // Set attachment value
  ((HelloServiceRequestSerializer) serializer).setAttachment("<attachmentData>" + attachmentData + "</attachmentData>");
  // Set attachment's content-type
  ((HelloServiceRequestSerializer) serializer).setAttachmentContentType("text/xml");
}
```

A random String as a message payload serves as a simple example, but in practice there's usually a more complex object that's used as a payload. For example, a ```Person``` class with three instance variables:

```
public class Person {
  private String firstName;
  private String lastName;
  private String SSN;

  public String toString() {
    return "{\"firstName\":\"" + this.firstName + "\", \"lastName\":\"" + this.lastName + "\", \"SSN\":\"" + this.SSN + "\"}";
  }
}
```

With ```Person``` class ```RequestFactory```'s lines 55-60 would look like this:

```
// Create a new service request which request data type is Person
ServiceRequest<Person> request = new ServiceRequest<Person>(consumer, producer, MessageHelper.generateId());
request.setUserId("tester");
// Initialize new Person object
Person person = new Person(...);
// Set person variable as request data
request.setRequestData(person);
```

If attachments are used, the below lines must be modified. ```attachmentData``` variable must contain the attachment value as a String.  

```
if (!clientArr[5].equals("0")) {
  // Person object as a String
  String attachmentData = person.toString();
  // Set attachment value
  ((HelloServiceRequestSerializer) serializer).setAttachment(attachmentData);
  // Set content type to application/json
  ((HelloServiceRequestSerializer) serializer).setAttachmentContentType("application/json");
}
```

#### HelloServiceRequestSerializer

The default implementation of ```serializeRequest``` method looks like this:

```
protected void serializeRequest(ServiceRequest request, SOAPElement soapRequest, SOAPEnvelope envelope) throws SOAPException {
  SOAPElement data = soapRequest.addChildElement(envelope.createName("name"));
  data.addTextNode((String) request.getRequestData());

  if (attachment != null && attachmentContentType != null) {
    AttachmentPart attachPart = request.getSoapMessage().createAttachmentPart(attachment, attachmentContentType);
    attachPart.setContentId("attachment_id");
    request.getSoapMessage().addAttachmentPart(attachPart);
  }
}
```

The above code generates the XML below (```request.getRequestData()``` returns "Test"):

```
<name>Test</name>
```

The XML presentation of the Person class could look like this:

```
<person>
  <firstName>...</firstName>
  <lastName>...</lastName>
  <SSN>...</SSN>
</person>
```

The implementation of ```serializeRequest``` that generates the above XML looks like this:

```
protected void serializeRequest(ServiceRequest request, SOAPElement soapRequest, SOAPEnvelope envelope) throws SOAPException {
  // Create "Person" element
  SOAPElement person = soapRequest.addChildElement(envelope.createName("Person"));

  // Create "firstName" child element under "Person"
  SOAPElement firstName= person.addChildElement(envelope.createName("firstName"));
  // Add value to "firstName"
  firstName.addTextNode(( (Person) request.getRequestData() ).getFirstName());

  // Create "lastName" child element under "Person"
  SOAPElement lastName= person.addChildElement(envelope.createName("lastName"));
  // Add value to "firstName"
  lastName.addTextNode(( (Person) request.getRequestData() ).getLastName());

  // Create "SSN" child element under "Person"
  SOAPElement ssn = person.addChildElement(envelope.createName("SSN"));
  // Add value to "firstName"
  ssn.addTextNode(( (Person) request.getRequestData() ).getSSN());

  if (attachment != null && attachmentContentType != null) {
    AttachmentPart attachPart = request.getSoapMessage().createAttachmentPart(attachment, attachmentContentType);
    attachPart.setContentId("attachment_id");
    request.getSoapMessage().addAttachmentPart(attachPart);
  }
```

The ```serializeRequest``` method implements the serialization of the request data from Java object to SOAP. [XRd4J](https://github.com/petkivim/xrd4j) library takes care of adding mandatory X-Road SOAP headers and other elements around the payload and the SOAP request generated by the Test Client looks like this:

```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI-TEST</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1234567-8</id:memberCode>
            <id:subsystemCode>TestClient</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI-TEST</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>9876543-1</id:memberCode>
            <id:subsystemCode>DemoService</id:subsystemCode>
            <id:serviceCode>personService</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>EE1234567890</sdsb:userId>
        <sdsb:id>ID11234</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <ns:personService xmlns:ns1="http://test.x-road.fi/producer">
            <ns:request>
                <ns:person>
                    <ns:firstName>...</ns:firstName>
                    <ns:lastName>...</ns:lastName>
                    <ns:SSN>...</ns:SSN>
                </ns:person>
            </ns:request>
        </ns:personService>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope> 
```

In addition to the code changes ```clients.properties``` file must be configured accordingly. **N.B.** After the modifications message body size and message attachment body size properties can be set to 0 as they don't have any effect. However, they **must not be removed** as the properties parser expects to find a fixed number of '|' separated fields.

```
# instance | memberClass | member | subsystem | msg body size (character cnt) | msg attachment size (character cnt)
client=FI-TEST|GOV|1234567-8|TestClient|0|0
# instance | memberClass | member | subsystem | service | version | namespace
service=FI-DEV|GOV|9876543-1|DemoService|personService|v1|http://test.x-road.fi/producer
```