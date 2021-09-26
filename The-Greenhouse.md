# Practice Plant
I have been growing one plant with the goal of "learning by doing."  My learning goals include:
- What is the ideal greenhouse to grow around 4 plants with succession planting.
- What organic/microbes/soil (i.e.: no synthetics) works for the easiest and healthiest progress from germination to harvest?
- What can I automate to let "tools do the work." (e.g.: self-filling humidifier, adjusting CO2 levels...I guess these are HVAC things?)
- What LED / lighting works best?

# Our Current Greenhouse
Our current greenhouse is in our kitchen.

![CNC view](images/cnc_side.jpg)

Use what we have is what I thought about when I decided to use the backend of the [M2 MakerMade CNC frame](https://makermade.com/collections/all/category_cnc-kit).  After all, we had finished our van conversion...I couldn't think what else I wanted to CNC that might cut my hand off...so...

The "build out" fell out from that initial decision.  It's a start on the journey.  We'll happily build a different Greenhouse when it makes sense to do so.  After all, projects that involve building are super fun.

My thought process was _what the heck..this is a prototype...go for it!_ what does that mean?  YIPPEEE!  Multiple trips to Home Depot.  The only challenge I have with Home Depot is the store closest to me seems staffed with men who are determined to hold onto the belief that older women are completely clueless and should move away from the aisles containing PVC..or PEX..or...well, anything except perhaps the kitchen appliances...but I diverge.  Regardless, I boldly bought the brown tarp that I cut to fit the back side of the frame.

The greenhouse is 8 feet in length.

![back view](images/greenhouse_back.jpeg)

Moving right along....
## The Innards
Here's a pan shot:

![pan shot](images/pan_greenhouse.jpg)

The tarp is silver on the inside which reflects the light, increasing the number of photons available to the plants.

Below the "bench" is a 40 gallon water tank.  There is a pump available to fill the humidifier (noted below) as well as irrigation (currently hooked up but not using because I'm not settled on the best way to water the plants).
### LED
The LED lights I am using are [Advanced Platinum Series P300](https://smile.amazon.com/gp/product/B00NTBS91Y/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1).
### Sensors
I use an [SCD-30 sensor](https://www.adafruit.com/product/4867) to provide CO2, air temperature, and relative humidity measurements.

![scd-30 in greenhouse](images/scd30_greenhouse.jpg)

### Humidifier
A humidifer sits to the left.

![humidifier](images/humidifier.jpg)

I made it so that a water pump could pump water into the container when the water is low.

I do not use a dehumidifier.
### CO2
A CO2 cannister controlled by a solenoid provides additional CO2.

![CO2](images/CO2.jpg)
### Relays
The CO2 solenoid, humidifier, and pumps are turned on and off using a bunch of relays I wired up.

![relays](images/relays.jpg)
### Hardware/Software
The SCD-30 sensor readings, turning the CO2 and pumps on/off are controlled with a mess of wires hosted on a Raspberry Pi. (_NOTE: In the future, this can be all cleaned up.  It is a mess because it was being built as I learned what was needed_).

![Rasp pi in greenhouse](images/rasp_pi.jpg)
### Monitoring
The Raspberry Pi collects data.  Then I use graphics viewing software (grafana) to observe.

![grafana screen shot](images/grafana_screenshot_sm.jpg)

So why do the CO2 and Humidity values go UP then DOWN?  Because I'm controlling them within a range using a simple on/off switch. __TODO: Wouldn't it be better to figure out a PID way of adjusting the value?__  Instead of reaching a constant value, the device (for example the solenoid on the CO2 cannister) gets turned on until a high threshold is reached.  At this point, the device (e.g.: solenoid) is turned off.  It will be turned on again when a low threshold is reached.  Admittedly, this is a very clumsy way of handling "dialing in!"

