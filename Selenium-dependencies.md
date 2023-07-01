If you use one of my Docker Compose YAML files to set up a Selenium instance, here are a couple of things you need to know about that for this project.

## Default port
The grid is created by default at "localhost" with port 4444. If for some reason you don't want to use that specific port, edit your local copy of the file and change all references to 4444 to whatever port you wish to use.

## Updating the properties file if required
The location for this grid is set in the wp-test-demo-selenium.properties file for the suite as "seleniumHost". It should be line 3, and it should look like this:

`seleniumHost=http://localhost:4444/wd/hub`

If you have your own Selenium instance set up, or if you change what port you're using in the YAML file, you should update that line in the properties file to reflect your changes.