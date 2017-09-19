Now copy the [impExplorerAgent.nut](https://github.com/initialstate/imp-office-hub/blob/master/impExplorerAgent.nut) file into your Agent code window:
<p align="center">
<img width="300" src="https://cloud.githubusercontent.com/assets/10930201/22485138/0e4a1520-e7ca-11e6-9b7a-507474a5bea7.png">
</p>

```squirrel

#require "InitialState.class.nut:1.0.0"

// Initialize your Initial State bucket
is <- InitialState("YOUR_ACCESS_KEY","impexplorer_officehub",":smiling_imp: impExplorer Office Hub");

function stream(data) {
    
    // Prepare data to be streamed
    local message = format("Data from my Explorer Kit! [Temp: %.2f | Humid: %.2f | Pressure: %.2f | Light: %.2f | Motion: %.2f]", 
        data.temp, data.humid, data.press, data.light, data.motion);
    server.log(message);
    
    local tempString = format("%.2f", data.temp);
    local humidString = format("%.2f", data.humid);
    local pressString = format("%.2f", data.press);
    
    if (data.light>=22000) {
        lightString <- ":city_sunset: lights on";
    } else {
        lightString <- ":night_with_stars: lights off";
    }
    if (data.motion==1.00) {
        motionString <- ":mens: motion detected";
    } else {
        motionString <- ":no_pedestrians: no motion";
    }
    
    // Stream formatted data
    is.sendEvents([
        {"key": ":thermometer: temperature (C)", "value": tempString},
        {"key": ":sweat_drops: humidity (%)", "value": humidString},
        {"key": ":balloon: pressure (hPa)", "value": pressString},
        {"key": ":high_brightness: light", "value": lightString},
        {"key": ":wave: motion", "value": motionString},
    ], function(err, data) {
        if (err != null) server.error("Error: " + err);
    });
}

// Register a function to receive sensor data from the device
device.on("reading.sent", stream);
```

**Remember to put your unique access key on line 4!**

Here we are accessing the device readings and converting them to strings for streaming. We are also basing whether the lights are on or off on the light level.

Now Build and Run!

![impide](https://cloud.githubusercontent.com/assets/10930201/22519311/79b17122-e875-11e6-86a1-0a57583847ca.png)

[<< Part 4: The Device Code](Part-4.-The-Device-Code) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)