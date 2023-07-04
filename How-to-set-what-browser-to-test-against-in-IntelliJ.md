If you're setting up to run my code in IntelliJ, here's some suggestions on how you can handle this.

By default, my BaseTest class is checking to see if there's a system property variable called "browser" set. I'm checking for this on the assumption that this will be passed in as part of the Maven command line, and if the variable is *not* set, I'm defaulting to Chrome. That line in my BaseTest looks like this:

`browser = (System.getProperty("browser") != null) ? System.getProperty("browser") : "chrome";`

The beauty about running Selenide here is, even if you haven't installed ChromeDriver, *you do not have to care*. So here are your options if you'd like to test against something besides Chrome.

## Change that line in BaseTest to something else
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