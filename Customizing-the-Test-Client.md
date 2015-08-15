This document describes how Test Client can be used for calling other services than [X-Road Adapter Example](https://github.com/petkivim/x-road-adapter-example). The default implementation calls X-Road Adapter Example's ```HelloService``` service using a random String, which size can be configured, as a parameter. The String can be placed in the message body and/or message attachment, and the same String is used in all the requests in a single execution. Calling some other service requires changes in the following classes:

* ```com.pkrete.xrd4j.tools.test_client.serializer.HelloServiceRequestSerializer``` : class that serializes SOAP requests
* ```com.pkrete.xrd4j.tools.test_client.request.RequestFactory``` : class that generates clients based on the config file

