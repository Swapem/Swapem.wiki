Refer here for JS api:

https://parse.com/docs/js/guide#objects


**Key Elements for Usage**

var Parse = require('parse/react-native');

Parse.initialize(
  "8ejr07x24pTYlxz76vCnQS1srDLuLH3mXTbPGJKh", 
  "4aUKjPF9Pl39GkIv1d7UcpNQU4LeRpu2kYdnZ6dk");


var DeviceLocations = Parse.Object.extend("DeviceLocations");
var deviceLocation = new DeviceLocations();

**Note that a "DeviceLocations" table has been initialized in Parse. If not, it will be lazily initialized after the following code.**

var DeviceLocations = Parse.Object.extend("DeviceLocations");
var deviceLocation = new DeviceLocations();

deviceLocation.save({
  UUID: "sampleUUID3",
  DeviceToken: "sampleToken3",
  Name: "Ann3"
}, {
  success: function(gameScore) {
    // The object was saved successfully.
    alert('New object created with objectId: ' + deviceLocation.id);
  },
  error: function(gameScore, error) {
    // The save failed.
    alert('Failed to create new object, with error code: ' + error.message);
  }
});