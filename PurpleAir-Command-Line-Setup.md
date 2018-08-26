# Purple Air
## Setup
1. Go to https://www.purpleair.com/map
2. Locate a nearby Station, and click on the AQI  (note the name)
3. Go to https://www.purpleair.com/data.json?fetch=true
4. Use Ctrl-F in your browser to search for the name in step 2, the note the station number on the far left of the line
5. Edit the purpleair.exe.config file.  Do not alter the api_url value.  This will remain the same for all users.
6. Update the station ID on the following line: <add key="aqi_station" value="**<selected station ID>**"/>
7. Replace the datapath with the location where you'd like the AQI and Log files stored.  Leaving this blank will place them in the folder where the program runs.  The application will need write permissions in the selected folder.
8. Update your timezone to reflect your STANDARD time offset from GMT.  This will write date/time to your output using local time, and will automatically account for daylight savings time.

## AQI Accuracy
PurpleAir returns the real-time reading from the station via the API.  The detail screen on their site is also showing real-time. Because the real-time AQI is based on readings seconds apart, you may get a slightly different AQI number even if you simultaneously run this program and update the PurpleAir.com/map page on their site.  AirNow, the official EPA website shows different AQI numbers because they publish a 24 hour average.  This program uses the EPA's algorithm to convert PM 2.5 to AQI, but the real-time data from PurpleAir.

## Update Frequency
This program does not automatically get the AQI on a schedule.  You'll need to either use Windows' Task Scheduler or have a home automation program run it periodically. I couldn't find any documentation indicating a limit on how often PurpleAir will allow you to call the API per day, but to prevent getting blocked, I recommend not running it more than once every 15 minutes.

