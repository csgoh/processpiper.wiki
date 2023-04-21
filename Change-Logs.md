If you have great ideas on how to improve ProcessPiper, please send me your ideas via [GitHub Discussions](https://github.com/csgoh/processpiper/discussions). Thanks!

<br/>

## 0.3.0 : 2023 Appil 21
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