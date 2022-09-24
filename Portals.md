Portals should always be added under portals:, if this is not the case they will not be recognized by the plugin.  

The structure of the file would be as following.  

portals:  
&nbsp; &nbsp; portalName:  
&nbsp; &nbsp; &nbsp; &nbsp; min:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; x:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; y:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; z:  
&nbsp; &nbsp; &nbsp; &nbsp; max:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; x:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; y:  
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; z:  
&nbsp; &nbsp; &nbsp; &nbsp; executes: command1, command2, event1, event2  

Multiple commands can be executed, they will always execute in order. Events can be executed as well, the available events will be listed below. Must be separated  by commas.  
<br/><br/><br/>
**Available Events**
* teleport server <server_name>
* teleport coordinate <x> <y> <z> <yaw> <pitch> (yaw and pitch are optional)