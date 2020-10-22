# SystemCall Plugins

All that is needed to write a plugin is the jar itself
simply add the MIPS.jar as a library and include the necessary classes



a basic example for a plugin with 4 System Calls would be 

```java
import org.parker.mips.PluginHandler.SystemCallPluginHandler.SystemCall;
import org.parker.mips.PluginHandler.SystemCallPluginHandler.SystemCallData;
import org.parker.mips.PluginHandler.SystemCallPluginHandler.SystemCallPlugin;

public class ExampleSystemCallPlugin extends SystemCallPlugin {

    ExampleFrame exampleFrame = new ExampleFrame();

    public ExampleSystemCallPlugin() {

        super(4, "Example_Plugin"); //initiates the plugin with 4 system calls with the name Example_Plugin

        this.addFrameToGUI(exampleFrame); //this lets the user open the exampleFrame from the UI

        SystemCallData[] scd = this.getSystemCallDataFromClass(this.getClass()); //loads the data stored in ExampleSystemCallPlugin

        this.systemCalls[0] = new SystemCall(scd[0], "EXAMPLE_SET_HOURS", this) { //make sure that the name entered here and the name in ExampleSystemCallPlugin match this is for verification
            @Override
            public void handleSystemCall() {
                exampleFrame.opExampleFrame();
                exampleFrame.setHours(getRegister(4));
            }
        };
        this.systemCalls[1] = new SystemCall(scd[1], "EXAMPLE_SET_MINS", this) {
            @Override
            public void handleSystemCall() {
                exampleFrame.opExampleFrame();
                exampleFrame.setMins(getRegister(4));
            }
        };
        this.systemCalls[2] = new SystemCall(scd[2], "EXAMPLE_READ_HOURS", this) {
            @Override
            public void handleSystemCall() {
                exampleFrame.opExampleFrame();
                setRegister(2, exampleFrame.getHours());
            }
        };
        this.systemCalls[3] = new SystemCall(scd[3], "EXAMPLE_READ_MINS", this) {
            @Override
            public void handleSystemCall() {
                exampleFrame.opExampleFrame();
                setRegister(2, exampleFrame.getMins());
            }
        };

    }

    @Override
    public void init() {
        //this can be used for any initiation after the constructor if needed
    }

}
```


**NOTE:** the method 

```java
getSystemCallDataFromClass(Class classType)
``` 
will not work unless the JSON file has the same 
name as the class AND is in the same package if you decide not to use this method the method 

```java
getSystemCallData(String path, Class classType)
```
and provide a internal path to the JSON file



**NOTE:** each SYSTEM_CALL_NUMBER and SYSTEM_CALL_NAME Must be unique
in the event there is a conflict ONLY the conflicting SystemCalls will not be loaded all others will

```json
[
	{
		"SYSTEM_CALL_NUMBER": 200,
		"SYSTEM_CALL_NAME": "EXAMPLE_SET_HOURS",
		"SYSTEM_CALL_DISCRIPTION": "sets the hours from $4.",
		"REGISTERS_READ_FROM": [4],
		"REGISTERS_WRITTEN_TO": [],
		"PC_REG_READ_FROM": false,
		"PC_REG_WRITTEN_TO": false,
		"HIGH_REG_READ_FROM": false,
		"HIGH_REG_WRITTEN_TO": false,
		"LOW_REG_READ_FROM": false,
		"LOW_REG_WRITTEN_TO": false,
		"MEMORY_READ_FROM": false,
		"MEMORY_WRITTEN_TO": false
	},
	{
		"SYSTEM_CALL_NUMBER": 201,
		"SYSTEM_CALL_NAME": "EXAMPLE_SET_MINS",
		"SYSTEM_CALL_DISCRIPTION": "sets the mins from $4.",
		"REGISTERS_READ_FROM": [4],
		"REGISTERS_WRITTEN_TO": [],
		"PC_REG_READ_FROM": false,
		"PC_REG_WRITTEN_TO": false,
		"HIGH_REG_READ_FROM": false,
		"HIGH_REG_WRITTEN_TO": false,
		"LOW_REG_READ_FROM": false,
		"LOW_REG_WRITTEN_TO": false,
		"MEMORY_READ_FROM": false,
		"MEMORY_WRITTEN_TO": false
	},
	{
		"SYSTEM_CALL_NUMBER": 202,
		"SYSTEM_CALL_NAME": "EXAMPLE_READ_HOURS",
		"SYSTEM_CALL_DISCRIPTION": "reads the hours slider and places the value into $2",
		"REGISTERS_READ_FROM": [],
		"REGISTERS_WRITTEN_TO": [2],
		"PC_REG_READ_FROM": false,
		"PC_REG_WRITTEN_TO": false,
		"HIGH_REG_READ_FROM": false,
		"HIGH_REG_WRITTEN_TO": false,
		"LOW_REG_READ_FROM": false,
		"LOW_REG_WRITTEN_TO": false,
		"MEMORY_READ_FROM": false,
		"MEMORY_WRITTEN_TO": false
	},
	{
		"SYSTEM_CALL_NUMBER": 203,
		"SYSTEM_CALL_NAME": "EXAMPLE_READ_MINS",
		"SYSTEM_CALL_DISCRIPTION": "reads the mins slider and places the value into $2",
		"REGISTERS_READ_FROM": [],
		"REGISTERS_WRITTEN_TO": [2],
		"PC_REG_READ_FROM": false,
		"PC_REG_WRITTEN_TO": false,
		"HIGH_REG_READ_FROM": false,
		"HIGH_REG_WRITTEN_TO": false,
		"LOW_REG_READ_FROM": false,
		"LOW_REG_WRITTEN_TO": false,
		"MEMORY_READ_FROM": false,
		"MEMORY_WRITTEN_TO": false
	}
]
```



 