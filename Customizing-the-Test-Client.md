This document describes how Test Client can be used for calling other services than [X-Road Adapter Example](https://github.com/petkivim/x-road-adapter-example). The default implementation calls X-Road Adapter Example's ```HelloService``` service using a random String, which size can be configured, as a parameter. The String can be placed in the message body and/or message attachment, and the same String is used in all the requests in a single execution. Calling some other service requires changes in the following classes:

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

The default implementation looks like this:

```

```