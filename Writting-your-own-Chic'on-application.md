As long as you know a bit of php and the Chic'on ecosystem, you can easily write your own application.
More information on the Chic'on smart lamp protocol [Here]( https://github.com/roiKosmic/chiconCube/wiki/Chic%27on-Smart-Lamp-Protocol-Description)

## 1 - Required informations and files

You will need following information and files to create and add any new application to the Chic'on application cloud.
  
Application information:
 * Application name
 * Application description
 * Application ledGroup list and type
 * Application ledGroups description
 * Application execution frequency  
Those information must be summarized in an xml file (application_name.xml)  
 
Applications files:
 * Application xml
 * Application icon 
 * Application config php script
 * Application execution php script

## 2 - The xml file

The xml file describes all the information of your application. It must have the following format:

```xml
   <application name=myApplication frequency=600000 icon="myApp.png"  cfg="config_myapp.php" exec="run_myapp.php">   
      <description>My first Chic'on application</description>   
       <ledGroupList>
            <ledGroup id=1 type="LTYPE_FADDING">
                <description>RGB led to indicate blablabla</description>
            </ledGroup>
            <ledGroup id=2 type="LTYPE_BLINKING">
                <description>Blink led to indicate blablabla</description>
            </ledGroup>
       </ledGroupList>
   </application>
```

For ledGroup, type attribute can be:
 * LTYPE_BINARY : A led able to be on or off
 * LTYPE_TRICOLOR : A led able to go off, green, orange, red
 * LTYPE_FADDING : A RGB led
 * LTYPE_BLINKING : A led blinking
 * LTYPE_BRIGHTNESS : A led going varying its intensity

More information [Here](https://github.com/roiKosmic/chiconCube/wiki/Chic%27on-Smart-Lamp-Protocol-Description##3-led-group-values)

## 3 - The config script

## 4 - The exec script

## 5 - Reviewing an example (Demo application)

## 6 - Adding your application to your own Chic'on application cloud

## 7 - Adding your application to www.chicon.fr
