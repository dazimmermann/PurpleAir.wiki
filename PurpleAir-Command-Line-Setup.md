# Purple Air
## Setup
1. Go to https://www.purpleair.com/map
2. Locate a nearby Station, and click on the AQI to open the detail view
3. Examine the URL and find the parameter detailsshowing=nnnn (nnnn will be your selected station ID)
4. Edit the purpleair.exe.config file.  Do not alter the api_url value.  This will remain the same for all users.
5. Update the station ID on the following line: <add key="aqi_station" value="**<selected station ID>**"/>
6. Replace the datapath with the location where you'd like the AQI and Log files stored.  Leaving this blank will place them in the folder where the program runs.  The application will need write permissions in the selected folder.
7. Update your timezone to reflect your STANDARD time offset from GMT.  This will write date/time to your output using local time, and will automatically account for daylight savings time.
