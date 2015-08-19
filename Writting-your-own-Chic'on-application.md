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

### A - Basics

The config script is run each time a user add your application to one of its device. It allows you to store configuration values (name/values pair) in the database. Those configuration values are per devices and per applicatin instance (one device can run the same application on different led Group). Those configuration values will be given to the exec script each time the application is executed.

Your config script must at least have the configure function

```php
function configure($args){

 return null;
 or
 return "congigure_arguments";
}
```
As long as the configure function return null, the chicon application clouds recall the function config with the arguments posted by the configuration form.
When it returns the configuration string in URL query style format, the string is stored on the database.
(Example : blinkingFrequency=120&unit=ms)
 
As a consequence we recommend adding a myForm function to display the configuration form.

```php
function myFrom($args){

 return "HTML_CONFIGURATION_FORM";
 }
```

### B - Simple example

Let's make a simple config.php example for an application which will blink a ledgroup at a particular frequency. We will need to input for this application during configuration:
 - a frequency (how fast led will blink)
 - a unit (how frequency is given (second or millisecond)
We will ask for user input thanks to an input text field for frequency and an select/option for unit.

```php
function configure($args){
  if(isset($args['frequency']) and isset($args['unit'])){
    //Second run, store configuration in database
    return "frequency=".$args['frequency']."&unit=".$args['unit'];
  }
  //First run, display input form
  echo myForm();
 // Return null to recall the config function with form values
  return null;
}

function myForm(){
 $str = "<H4>Please enter blink frequency</H4>";
 $str .= "<INPUT name='frequency' type='text'/>";
 $str .= "<H4>Choose unit frequency</H4>";
 $str .= "<SELECT name='unit'>";
 $str .= "<OPTION value='ms'>millisecond</OPTION>";
 $str .= "<OPTION value='s'>second</OPTION>";
 $str .= "</SELECT>";
 return $str;
}

```

## 4 - The exec script

### A - Basics

The exec script is run frequently (on application frequency parameter - look at xml). The Chic'on device triggered the execute function. The functions return an arry of LEDGroup values.

The exec script must contain at least the two following functions:
 * execute($args) : function triggered by the Chic'on device frequently (frequency defined per application)
 * ledSelected($led,$args=null) : function called if user select a ledGroup belonging to this application. 

The ledSelected function returns null if you do not want to update the config arguments. Otherwise you return a new query string that will be stored in the database.
When the ledSelected function is triggered, the Chic'on application cloud call the execute function just after. As a consequence, after the led selection process, your device will receive the new ledGroup values.

```php
function executete($args){

 return array();
}
```
The returned arrays depends on number of LedGroup managed by the application. Type of each led Group.
Example of an array returned by the application described by the xml given in example at section 2:
```php
array(0=>array("id"=> 1,"value"=>array($red_value,$green_value,$blue_value)),1=>array("id"=>2,"value"=> array($blink_frequency)));
```

```php
function ledSelected($led,$args=null){

 return null;
or 
 return "congigure_arguments";

}
```
### B - Simple exemple

## 5 - Reviewing an more complicated example (weather application)

In the chiconServer repository, you will find various application config and execute scripts in /chicon/srvScript folder.

## 6 - Adding your application to your own Chic'on application cloud

## 7 - Adding your application to www.chicon.fr

Publish any new application to the chiconThirdPartyApplication repository. I will add them after a period of test and final validation.