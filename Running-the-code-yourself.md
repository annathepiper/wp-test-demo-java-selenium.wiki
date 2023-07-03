If you'd like to try running this test suite yourself, you will need to go through the following steps. You can of course skip any steps pertaining to tools you may already have installed.

## 1. Install IntelliJ
[IntelliJ IDEA](https://www.jetbrains.com/idea/) is my IDE of choice for working in Java, and this project was built using that. I'm using the Community Edition.

I provide my IntelliJ IML file as part of the checked in code on this repo, as well as my Maven POM.XML. With those two files as well as the actual project code, you should be able to reconstruct the project locally on your system.

(If you happen to prefer [Eclipse](https://www.eclipse.org/ide/), you could also try running the code in that. I haven't yet done it personally, though, so cannot attest to how well that works. I will update this wiki when I can confirm this, since i also have Eclipse on my system. For now, though, I recommend using IntelliJ.)

## 2. Install Docker
[Docker](https://www.docker.com) is a fundamental part of this project. The test Wordpress site I'm working with sits in a Docker container, and so does the Selenium grid I use to power the testing. Get whatever version of Docker is appropriate for your system. As of July 2023 I have successfully run this project with Docker installs on both Windows and Linux, and confirmation on MacOS is pending.

## 3. Install Git and check out this project
If you're reading this wiki I'm going to assume that:

1. You're already familiar with Git and how it works, and
2. You've already got Git installed on whatever machine you want to run my code on.

If you don't happen to have Git installed yet, you can find more info on how to do that on [Github's help page about that](https://github.com/git-guides/install-git).

Then check out this repo's project to your system. 

## 4. Get one of my Docker Compose YAML files
Go over to my [misc-configs](https://github.com/annathepiper/misc-configs) repo, check that out as well, and get one of my Docker Compose YAML files from there.

If you have your own instance of Selenium running already, you can use wp-docker-compose.yml to just bring up the Docker container with the test Wordpress site.

Otherwise, use wp-sel-docker-compose.yml, which includes both the Wordpress containers and the Selenium grid containers.

## 5. Bring up the local instance of Wordpress
Use the YAML file you select to launch your local instance of Wordpress. You should be able to use Docker Compose to launch the containers in your command line. I typically do this in the misc-configs directory in my Github workspace, and the command I use to launch looks like this:

`docker-compose -f wp-sel-docker-compose.yml up -d`

I prefer to run in detached mode, which is what the -d argument is for. Leave that argument out if you wish.

## 6. Import the test data into the Wordpress install
By default, when you bring up the Wordpress site, it will be a brand new install with no data in it. You will need to import my provided test data.

Have a look at the wiki on my misc-configs repo for more help on how to do this if you need it. I'm not going to cover that here, as those instructions are relevant to all repos for this project and I don't want to duplicate that information on every single repo. 

## 6. Import the project into your IntelliJ
Pull my project into your IntelliJ. The provided IML file should be helpful with this.

## 7. Create a TestNG configuration you can use to run the test cases
You'll want to use the provided testng.xml file to create a configuration you can use to run the test cases. It's a suite file, so choose "Suite" in the configuration settings. All other settings can remain as default.

See [[How to set what browser to test against in IntelliJ]] for additional info on how to specify your target browser.

## 8. You're done.
You should now be ready to run.