If you have great ideas on how to improve ProcessPiper, please send me your ideas via [GitHub Discussions](https://github.com/csgoh/processpiper/discussions). Thanks!

## Future Implementations:
* Group artefact
* Text annotation
* Events
  * Terminate end event
* Activities
  * User task
  * Script task
  * Manual task
  * Business rule task
  * Service Task
  * Send Task
  * Receive Task
* Gateways
  * Complex gateway
  * Event-based gateway to start a process
  * Parallel event-based gateway to start a process
* Data
  * Data object
  * Data Store
* Flow
  * Association
  * Data association
* BPMN validation rules
  * Always use Start and End events
  * Use gateways to depict split or merge of flows
  * Alway place an Activity that will determine the diverging conditions(s) just before a diverging Gatway of type Exclusive, Inclusive and Complex

<br/>

## 0.4.1 : 2023 June 23 :fire:
* Revamped elements placement logic. The code is much easier to maintain and the display layout is more compact.
* Added collision detection logic. The connect lines would now avoid overlapping with element shape. It is not perfect, but hopefully it is a step in the right direction.
* Enhanced English like `PiperFlow` syntax. You can now specify `width` in the syntax.
* Cleaned up code further.

## 0.4.0 : 2023 May 16
* Removed the dependency of Arial font on Linux system. i.e. The following commands to install MSCoreFonts is no longer required.
    * sudo apt install ttf-mscorefonts-installer
    * sudo fc-cache -f
* Added Message, Signal, Conditional and Link event types
* Added Event gateway type
* Code clean up

## 0.3.1 : 2023 April 28
* Added '#' comment line to text2diagram method
* Calling render() method without providing output file name will not result in random png file generated

## 0.3.0 : 2023 April 21
* Added validation and exception messages when pool, lane, element or connection are not added to the diagram.
* text2diagram.render() now return generated code and the diagram in PIL.Image format
* Accommodate for extra tabs, spaces and newline characters when generating diagram using plain text method.

## 0.2.0 : 2023 April 17
* Able to add connection label when rendering diagram with text2diagram library. Eg: login-"credentials"->display_dashboard


## 0.1.0 : 2023 April 16
* Initial beta release.
* Generate BPMN diagram using plain text or python code.
* Supported BPMN elements:
  * Event: Start, End, Timer, Intermediate
  * Activity: Task, Subprocess
  * Gateway: Inclusive, Exclusive, Parallel
* Comes with 4 colour themes:
  * GREYWOOF
  * BLUEMOUNTAIN
  * ORANGEPEEL
  * GREENTURTLE