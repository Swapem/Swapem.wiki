Refer here for JS api:

https://parse.com/docs/js/guide#objects


**Key Elements for Usage**

var Parse = require('parse/react-native');

Parse.initialize(
  "8ejr07x24pTYlxz76vCnQS1srDLuLH3mXTbPGJKh", 
  "4aUKjPF9Pl39GkIv1d7UcpNQU4LeRpu2kYdnZ6dk");


var DeviceLocations = Parse.Object.extend("DeviceLocations");
var deviceLocation = new DeviceLocations();

deviceLocation.set("UUID", "sampleUUID");
deviceLocation.set("DeviceToken", "sampleToken");
deviceLocation.set("Name", "Ann");

deviceLocation.save(null, {
  success: function(deviceLocation) {
    // Execute any logic that should take place after the object is saved.
    alert('New object created with objectId: ' + deviceLocation.id);
  },
  error: function(deviceLocation, error) {
    // Execute any logic that should take place if the save fails.
    // error is a Parse.Error with an error code and message.
    alert('Failed to create new object, with error code: ' + error.message);
  }
});
