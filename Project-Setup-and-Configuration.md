# Project Setup and Configuration

## Dependencies:
* Java version 1.8
* Maven plugin
* TestNG plugin
* ExtentReports jars (if using Maven, then no need to install this separately)
* Selenium jars (if using Maven, then no need to install this separately)

## Project source code
Project source code is written in IntelliJ IDEA. Project is also Mavenized to make import easier.  However, an exported format for Eclipse is also included in case project needs to be imported in Eclipse.

## Project Structure
Src
-main
-test
--java
---pages (package for Page Object Models)
----ExtendedPage.java
----NavBar.java
---tests (package for tests)
----AccuweatherTest.java (class containing tests. This class extends TestBase.java)
----TestBase.java (class containing setup of the tests)
-pom.xml
-testng.xml

## Changes to be made in classes after importing them

### TestBase.java

    String htmlReportPath = "C:\\Screenshots/MyOwnReport.html"; //Path for the HTML report to be saved
Replace the path with the path on your local system where you want the HTML Report and screenshots to be saved.

    System.setProperty("webdriver.chrome.driver", "C:\\selenium-java-3.4.0/chromedriver.exe");
Replace the path and driver with location and naming of driver you want to use for Selenium
