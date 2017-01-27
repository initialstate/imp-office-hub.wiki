The ImpExplorer already comes with temperature and humidity, motion (gyroscopic), and pressure sensors in addition to a programmable LED. But if those just aren't enough for you, it also offers two I2C Grove headers and two analog/digital Grove headers.

If you've never used [Grove](http://wiki.seeed.cc/Grove_System/) connectors before, they are a super simple way to wire sensors without any soldering or knowledge of which wire goes where. You just plug one end into the sensor and the other end into the board.

For this project, I decided that I wanted to know relative light level (because the lights in our office are motion sensitive and I thought it would be interesting to know when the cleaning crew rolls through) and if there was motion detected at the door (the only point of entry or exit). So I used an analog light sensor and a PIR motion sensor.

In my project and code, I connected the light sensor to pin 5 and the motion sensor to pin 2.

> Note: You could use the ImpExplorer's onboard accelerometer to determine when the door is opened/closed if the ImpExplorer was attached to the door. I'd rather plug my board into the wall instead of using batteries, so I chose a different motion sensor.

[<< Part 2: Configure the IDE](Part-2.-Configure-the-IDE) - [Part 4: Putting it All Together >>](Part-4.-Putting-it-All-Together)