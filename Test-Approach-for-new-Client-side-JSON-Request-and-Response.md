## Feature Summary: 
A JSON request containing the ID and timestamp fields will be sent by the client (extension) to the server every hour. The server will return a status code of either:  2xx, 3xx, 4xx, or 5xx. 

Feature details: 
* Every hour a JSON request will be sent to the server
* JSON contains only an ID and a timestamp
* The exact ID and timestamp can be checked in the extension 
* The server will respond with a code: 
   * 2xx - timestamp is updated to the current date
   * 3xx or  5xx  - request is retired once, after 1 minute
   * 4xx - The ID and timestamp are deleted from the extension and the request should not be sent again

### JSON example: 

```
{
     id: "1", 
     timestamp: "2023-01-01" 
}
```


## Test Approach

Testing should be around the following use cases and possibilities: Each one of the following may require one or more test cases to test. Access to the extension and server will be required for the tester. Depending on more flesh-out requirements. This test approach focuses on the client side. 

1. Happy path. When a valid request is sent the server should respond with a 2xx status code and the timestamp should be updated correctly. Validation of timestamp and ID in extension. 
1. Retry testing. When the server responds with a 3xx or 5xx status code, after 1 minute the request should retry with an updated timestamp. Verify that the retry happens and check the correct timestamp and ID. 
1. ID deletion. A 4xx status code will delete the ID and its timestamp from the system. Check to ensure that happens as well as verify that the request is not sent again. Check the deleted ID to verify. 
1. Invalid timestamps. A request with an invalid timestamp has been sent and should be handled gracefully and throw an expected error. 
1. Fields missing. Expected error and handled gracefully when either an ID or timestamp or both are missing fields. 
1. Additional fields. Fail gracefully with an error thrown indicating an additional unexpected field  OR should ignore the additional field(s) (check requirements) 
1. Network failure. Verify that no connection can be made to the server and that it is handled gracefully, possibly with an error message. Another attempt should be retried after a certain amount of time. Must find a way to simulate a network failure. 
1. Load handling. Multiple requests are sent simultaneously and should be able to be handled without any performance degradation or other issues. can test with an artificially stressed network as well. 
1. Multiple browsers with different timings. Similar to load testing, and can be potentially rolled into it, this tests multiple browsers open at different times to ensure each request is handled correctly. The difference is that load testing will happen at the same time, while this testing will occur throughout the hour (e.g., a new different browser opens every 10 mins). Try various browsers (e.g. Chrome, Firefox, etc.)  
1. Browser closed. Verify that no requests are sent during the time that the browser is closed and no errors take place

Some initial test cases are in their first draft and can be provided upon request. 
