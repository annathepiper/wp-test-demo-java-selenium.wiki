If you're setting up to run my code in IntelliJ, here's some suggestions on how you can handle this.

By default, my BaseTest class is checking to see if there's a system property variable called "browser" set. I'm checking for this on the assumption that this will be passed in as part of the Maven command line, and if the variable is *not* set, I'm defaulting to Chrome. That line in my BaseTest looks like this:

`browser = (System.getProperty("browser") != null) ? System.getProperty("browser") : "chrome";`

Now obviously, if you don't have Chromedriver on your system, or if you're not running my Selenium grid, this won't work. So here are your options. Pick whichever option below works best for you.

## Use my Selenium grid
If you're using my Selenium grid, you should have containers for Chrome, Firefox, and Microsoft Edge available in that. If you don't want the code defaulting to the Chrome container, pick one of the others.

## Use your own Selenium grid
If you're using your own Selenium grid, you can change my line to reflect whatever browser you want from your own grid.

## Using your own Selenium without a grid
This section is if you're not wanting to test against a grid but you still have a local Selenium install.
### Unset Selenide.remote
My code explicitly sets a remote/grid locale for Selenium, so if you have a local Selenium install without a grid, you should unset the remote value. It's in BaseTest and the line looks like this:

`remote = rb.getString("seleniumHost");`

Comment this out if you don't want it.

### Install ChromeDriver
If you want to automate against Chrome, it's not adequate to have the actual Chrome browser installed on your system. Google doesn't let automation hit that browser by default. You have to have ChromeDriver.

You can download a current version of ChromeDriver [at the ChromeDriver downloads page](https://chromedriver.chromium.org/downloads).

## Change that line in BaseTest to a browser you have on your system
If you want to use a different browser on your system instead of Chrome, you can change that line in BaseTest. 

If you want it to default to Firefox, edit the end of the line to say "firefox" instead of "chrome". Note the lower case f. You want to say "firefox", not "Firefox".

If you want it to default to Edge, edit the end of the line to say "MicrosoftEdge". Again, note the capitalization here. That's important. 

## Create a TestNG configuration in IntelliJ that will set the browser you want (recommended approach)
IntelliJ has the ability to let you set a specific TestNG configuration, and this includes passing in specified parameters.

If you're running my Selenium grid, which includes nodes for Chrome, Firefox, and Edge, you can set up TestNG configurations for all three of them. And in fact, IntelliJ will even let you run them in parallel against the grid if you turn on the "Allow multiple instances" checkbox.

Look for the JDK Settings tab in your TestNG configuration, and specifically, the VM options field in that. Add a parameter to that that should look like one of the following:

1. `-Dbrowser=chrome`
2. `-Dbrowser=firefox`
3. `-Dbrowser=MicrosoftEdge`

Here's a screenshot example of what this looks like on my system.

![Screenshot of example TestNG config](https://github.com/annathepiper/wp-test-demo-java-selenium/blob/main/screenshots/testng-config-example.png)

Note that my screenshot here shows three configs on the left, each one named to indicate which browser it's talking to. Also note the "Allow multiple instances" checkbox at the upper right part of the screenshot.

My three configs in IntelliJ each set the browser variable as described above, and each one has Allow multiple instances checked. This lets me run all three configurations simultaneously in IntelliJ, and use all three nodes on my Selenium grid.