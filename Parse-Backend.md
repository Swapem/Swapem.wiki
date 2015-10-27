Refer here for JS api:

https://parse.com/docs/js/guide#objects


**Key Elements for Usage**

    var Parse = require('parse/react-native');

    Parse.initialize(
      "8ejr07x24pTYlxz76vCnQS1srDLuLH3mXTbPGJKh", 
      "4aUKjPF9Pl39GkIv1d7UcpNQU4LeRpu2kYdnZ6dk");


    var DeviceLocations = Parse.Object.extend("DeviceLocations");
    var deviceLocation = new DeviceLocations();

    var point = new Parse.GeoPoint({latitude: 40.0, longitude: -30.0});
    var point2 = new Parse.GeoPoint({latitude: 40.0, longitude: -40.0});
    alert('km between point and point2: ' + point.kilometersTo(point2));
    alert('radians between point and point2: ' + point.radiansTo(point2)); 

    deviceLocation.save({
      UUID: "sampleUUID3",
      DeviceToken: "sampleToken3",
      Name: "Ann3",
      Searching: false,
      Location: point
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