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
            <ledGroup id=1 type="LTYPE_FADDING" name="myRGB ledGroup">
                <description>RGB led to indicate blablabla</description>
            </ledGroup>
            <ledGroup id=2 type="LTYPE_BLINKING" name="my blinking LedGroup">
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
function execute($args){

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

Let's keep our example of the blinking LED we took for the config script section.
Our exec script will just retrieve the two args (unit and frequency), if unit is in second it will convert in millisecond and return the array.
Let's say a led selection will multiply the frequency (slower down) the on/off blinking frequency.
The code will look like :

```php
function execute($args){
     //Retrieving configuration arguments
     parse_str($args,$arr);
     $freq = $arr['frequency'];	
     $unit = $arr['unit'];
     if($unit=="s"){
     //Conversion in ms
        $freq = $freq*1000;
     }
     return  array(0=>array("id"=> 1,"value"=>array($freq)));      
}

function ledSelected($led,$args=null){
   if($args!=null){ 
      parse_str($args,$arr);
      $freq = $arr['frequency'];	
      $unit = $arr['unit'];
      $freq = 2*$freq;
      return "frequency=".$freq."&unit=".$unit;
   }
   return null;
}
```

## 5 - Reviewing an more complicated example (weather application)

In the chiconServer repository, you will find various application config and execute scripts in /chicon/srvScript folder.

## 6 - Adding your application to your own Chic'on application cloud

For the moment, I did not have created a script installing the application based on the required files and xml yet.
So you will need to modify directly the database and copy and paste files to the right location.

### Database modification

You must modify the following tables - exemple values are given for application described in xml (section 2)

 * service_list : Instert a new line, required fields are  
srvGlobalId : auto increment field  
common_name: myApplication  
icon: css/images/myApp.png  
description: My first Chic'on application  
exec_script: srvScript/exec_myApp.php  
config_script: srvScript/config_myApp.php  
exec_freq: 600000   

When inserted, write down the srvGlobalId.

* led_service_list : Insert a line per ledGroup.  
First ledGroup:   
id: auto increment field  
id_led_service: 1  
id_service: srvGlobalId you writed down  
led_type: 3 (Look at the led_type table, id=3  is LTYPE_FADDING led)  
common_name: myRGB ledGroup  
description: RGB led to indicate blablabla  

Second ledGroup:  
id: auto increment field  
id_led_service: 2  
id_service: srvGlobalId you writed down  
led_type: 4 (Look at the led_type table, id=4  is LTYPE_BLINKING led)  
common_name: myBlinking ledGroup  
description: Blinking led to indicate blablabla  

### File location

* copy your icon file in /chicon/webSite/css/images folder
* copy your exec_script in /chicon/srvScript folder
* copy your config script in /chicon/srvSript folder

## 7 - Adding your application to www.chicon.fr

Publish any new application to the chiconThirdPartyApplication repository.
Each application must be a folder with all needed files in it:
* config script file
* exec script file
* xml file
* icon file

 I will add them in the public Chic'on application cloud after a period of test and final validation.