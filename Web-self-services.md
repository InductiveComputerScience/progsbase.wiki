Self-service is a global trend helping to lower cost in supermarkeds, airports, fast-food restaurants, banks, car-parks, etc.

Web self-services is the latest addition to this trend: Instead of having to pay for computing the customers' tasks, give them the code and let them compute it themselves! Reduced server costs and faster response times will ensue.

## How it works
Ordinary web services work by getting a request, processing it on the server and then responding with the result. Web self-services work by instead sending the code that will produce the result. The code is executed on the customer's machine and the result is used. As in other cases where self-service is used, not all services should be made self-service, but a surprising amount can.

An important aspect of web self-services is delivering code for the customer's platform: iOS apps runs compiled objective-C or compiled Swift (usually ARM-binaries), the web-browser runs JavaScript, the android app runs compiled Java (JVM bytecode), the desktop app runs compiled C (x86 binaries), etc.

The self-service code can be easily cached on content delivery networks (CDNs) to further reduce server costs.

## Example 1
An online photo storage and editing service has a single page web app and apps for iOS and android devices. All the apps have filters that the customers can apply to their photos. Instead of sending the image to the server, applying the filters and sending the image back, the code is sent to the user and executed on the customer's machine, applying the filter on the image directly. JavaScript code is sent to the web app, ARM binaries to the iOS apps and JVM bytecode to the android apps.

This saves a lot of bandwidth and compute hours on the online photo service server infrastructure.

## Example 2
A company sells an online service for for technical analysis on stocks and financial instruments. Instead of running the technical analysis algorithms on their servers, they deliver the code to the customer, and the customer can run complex and compute intensive technical analysis on his linux desktop application. The code is delivered in C and compiled behind the scenes and run.

## Platforms for web-self services
[Progsbase](https://www.progsbase.com/) is a platform for developing and delivering code for web-self services. Code uploaded on the platform can be converted to and delivered in any of the supported languages: currently Java, C, C++, JavaScript, C#, PHP, Python or Visual Basic.

[The progsbase repository](https://repo.progsbase.com/) hosts a collection of free, open source web self-services. Private programs are also hosted and will only be served to authenticated requests.