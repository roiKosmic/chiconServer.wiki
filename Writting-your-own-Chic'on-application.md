As long as you know a bit of php and the Chic'on ecosystem, you can easily write your own application.

## 1 - Required informations and files

You will need following information and files to create and add any new application to the Chic'on application cloud.
  
Application information:
 * Application name
 * Application description
 * Application led list and type
 * Application leds description
 * Application execution frequency  
Those information must be summarized in an xml file (application_name.xml)  
 
Applications files:
 * Application xml
 * Application icon 
 * Application config php script
 * Application execution php script

## 2 - The xml file
```xml
   `<application name=myApplication frequency=600000 icon="myApp.png"  cfg="config_myapp.php" exec="run_myapp.php">`   
   `   <description>My first Chic'on application</description>`   
   `    <ledList>`
   `         <led id=1 type="">`
   `             <description>RGB led to indicate blablabla</description>`
   `         </led>
   `         <led id=2 type="">`
   `             <description>Blink led to indicate blablabla</description>`
   `         </led>
   `    <\ledList>`
   `</application>`


## 3 - The config script

## 4 - The exec script

## 5 - Reviewing an example (Demo application)