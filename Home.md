![TestUI](https://github.com/testdevlab/TestUI/blob/master/ReadmeResources/testui6.png)
## Introduction

The idea of “TestUI” was born from a desire of having a simpler way to automate tests for mobile.
A framework that would allow you to concentrate merely on writing test cases and not coding for hours until
finally discovering why your Appium server or your device did not connect to your scenarios or why the
functions you wrote does not work as they should.

At first you will probably be happy to have a faster way of creating the Appium server and driver, but the framework
does much more than that! It provides a fluent API which makes your code readable, simple and efficient. This framework was inspired by a similar one for desktop browser automation (Selenide), so for those who have worked with it will find the methods quite similar. Now let's check how it looks...

## Quick Start

Basic requirements and steps to start using TestUI

First to start using it you can include it as a dependency in your pom.xml using jitpack:

```
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
     </repositories>
     
      <dependencies>
             <dependency>
                 <groupId>com.github.testdevlab</groupId>
                 <artifactId>TestUI</artifactId>
                 <version>1.2.8</version>
             </dependency>
      </dependencies>
```

In version you can use Version or the commit reference to get the latest update or a specific one.

If you are using gradle:

```
repositories {
            maven { url 'https://jitpack.io' }
        }
		
dependencies {
        implementation 'com.github.testdevlab:TestUI:1.2.8'
    }
```

### Setup

The framework is based on Java, therefore you will need to **install Java 8 or above**.

Then the setup depends on what platform or platforms you want to test on.

* Android - Appium setup for Android (Node.js, Android SDK, JDK, Appium)
* iOS - Appium setup for iOS (Node.js, Xcode, Carthage, Appium)
* Desktop browser - Selenide does everything for you :) No additional steps

For Appium setup check out their [page](http://appium.io/) and you can see if the setup was successful by using appium-doctor.

### Try out with existing tests

* Download this repository
* Go to repo in terminal: `cd path/to/repo/`
* Execute the test:
* * Android: connect device or start emulator and run `mvn clean -Dtest=TestAndroid test`
* * iOS: connect device or start simulator and run `mvn clean -Dtest=TestIOS test`
* * Desktop Browser: have Chrome installed and run `mvn clean -Dtest=TestBrowser test`

## Code Examples

Android app as a JUnit test case:

<pre>
    @Test
    public void testAndroidApp() {
        Configuration.automationType = Configuration.ANDROID_PLATFORM;
        Configuration.androidAppPath = "1188.apk";
        open();
        Ex("//android.widget.Button[@text=\"Catering\"]").given().waitFor(10).untilIsVisible().then().click();
        EE(byId("lv.lattelecombpo.yellowpages:id/label")).get(1).then().waitFor(5).untilIsVisible().and().click();
        System.out.println(EE(byId("lv.lattelecombpo.yellowpages:id/label")).then().findByVisible().and().getText());
    }
</pre>

Android browser as JUnit test case:

<pre>
    @Test
    public void testAndroidBrowser() {
        Configuration.automationType = Configuration.ANDROID_PLATFORM;
        open("https://www.google.com");
        E(byXpath("//input[@name='q']")).given().waitFor(5).untilIsVisible().then().sendKeys("TestUI");
        E(byXpath("//button[@class='Tg7LZd']")).given().waitFor(10).untilIsVisible().then().click();
    }
</pre>

IOS App as JUnit test case:

<pre>
    @Test
    public void testIOSApp() {
        Configuration.automationType = Configuration.IOS_PLATFORM;
        Configuration.iOSVersion = "12.2";
        Configuration.iOSAppPath = "testapp.app";
        Configuration.iOSDeviceName = "iPhone 6";
        open();
    }
</pre>

IOS browser as JUnit test case:

<pre>
    @Test
    public void testIOSBrowser() {
        Configuration.automationType = Configuration.IOS_PLATFORM;
        open("https://www.facebook.com");
        E(byXpath("//input[@name='email']")).getSafariFacebookEmailDiv().click();
    }
</pre>

One Liner code JUnit test case:

<pre>
    @Test
    public void testIOSBrowserOneLine() {
        Configuration.automationType = Configuration.IOS_PLATFORM;
        open("https://www.facebook.com")
           .setElement(byXpath("//input[@name='email']")).getSafariFacebookEmailDiv().click();
    }
</pre>