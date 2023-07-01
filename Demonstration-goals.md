Here's where I elaborate on what I hope to demonstrate from my skillset in this project.

## Use of properties files
I use two different properties files in this suite, one to control behavior of log4j, and the other to provide all the strings, element IDs, XPaths, etc. that Selenium needs to do its work. I store all of these in a properties file so that I can have them all in one place, and not have to hardcode them into all my various tests. This makes changes a lot easier, as I just have to change any given string once in the single file, and have it get picked up automatically by all the tests that require it.

## Use of TestNG
When I run this automation in IntelliJ, I'm using TestNG to do it. This includes annotation of test methods as well as the @BeforeSuite, @BeforeClass, and @BeforeMethod tags.

## Use of Maven
Maven is the other critical part of this project within IntelliJ. It controls the dependencies I need for the tests to run, and also allows me to run the tests directly in Maven. This is useful not only within IntelliJ, but *also* for setting up test Jenkins jobs to run the suite as well.

## Use of Docker
Docker is heavily involved in this project. The test Wordpress site runs inside a Docker container, as does the Selenium grid I use to power the tests.

See my [misc-configs](https://github.com/annathepiper/misc-configs) repo for more information about how the Docker containers in question are set up. For purposes of this particular wiki, I'll just note that I wanted both the test site and the Selenium grid in Docker containers, so that I could bring them up and down as required on my development machine.

## Use of Selenide
It is super important to note that I am *not* using standard Java Selenium directly. Instead, I'm using a framework called Selenide to run the tests.

The main reason for this: Selenide does some heavy lifting for me, and makes it so that I don't have to care about things like creating a driver and then getting rid of it when I'm ready to shut down a page. All I have to do is worry about the direct tests I want to write. Also, I really like Selenide's concise syntax!

## Use of Java inheritance
I invoke Java class inheritance a couple of ways in this test suite:

1. To do a bunch of setup in my BaseTest class and pass it down to all the children
2. To pass specific tests from a parent test class to a child, so that I can do the same tests against different parts of the site