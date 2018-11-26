Go to [Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Imp%20Office%20Hub%20-%20%5BSU%5D%20-%20Initial%20State%20webpage) and check out your new bucket entitled ":smiling_imp: impExplorer Office Hub".

The script is designed to send sensor readings every *sleepTime* (120 seconds or 2 minutes in this case), _or_ whenever motion is detected. It takes readings every 10 seconds, but doesn't send them until it's time or there's motion. It'll be a little bit before you have a lot of data to look at, but here's an example of my dashboard after 2 weeks:

![impexplorerdashboard](https://cloud.githubusercontent.com/assets/10930201/22519517/2682b29e-e876-11e6-8ba1-17963f5c88e4.png)

Pretty neat, huh?

You'll notice in the Agent code that I stream "lights on" or "lights off" based on the light level. I determined the cutoff number by observing the light sensors measurements over a few days. The line graph made it pretty obvious:

<img width="100%" alt="impexplorerlight" src="https://cloud.githubusercontent.com/assets/10930201/22525113/98fa4e8a-e88b-11e6-835c-13f7e3e256d8.png">

I also converted the temperature reading from Celsius to Fahrenheit using Initial State's [real-time expressions](https://support.initialstate.com/hc/en-us/articles/360002999932-Introduction-to-Real-Time-Expressions?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Imp%20Office%20Hub%20-%20%5BFUS%5D%20-%20Expression%20Support).

And don't forget - with the Electric Imp IDE you can change your device's code on the fly, even if it's at home and you're at work!

But did I really need to give you another reason to like the Imp after that light-programming, BlinkUp black magic?

[<< Part 4: The Agent Code](Part-4.-The-Agent-Code)