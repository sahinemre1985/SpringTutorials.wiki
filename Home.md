Welcome to the SpringTutorials wiki!

## **01-1-SpringCoreXMLConf** 
is a Spring Core project covers **IOC (inversion of Control)** and **DI (dependency injection)** by configuring XML files.
There is a Report interface implemented by some report classes (ReportDeposits and ReportCredits).
Report interface is also dependent to Mizan interface implemented by ReportingMizan.
Thus Report implementation classes need Mizan objects inside itself. For this purpose spring dependency injection methods have been used.

### springdemoproject 
 package is for constructor injection and uses _applicationContext.xml_ 

> the main method: SpringDemoApplication


### springdemoprojectSetterInjection
package is for setter injection and uses _applicationContextSetterInjection.xml_
> the main method: SpringDemoApplication

***