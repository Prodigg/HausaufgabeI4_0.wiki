# Purpose

This section outlines the prosses of adding a new input or output variable in the ARDeviceAPI_t

When code is described the `[...]` is used to symbolised other code that may be present but is irrelevant.

# adding a new input variable

To add a new input variable, the ARDeviceAPI_t class must be eddited. This is very different than other interfaces in the system. These systems use a reister system or a subscribe & publish system. 

## 1. add variable in VAR_INPUT

This could look like this: 
```TwinCAT 
[...]
VAR_INPUT
	// input varables for ARDevice
	lmpRunning : BOOL := FALSE; // true when mashine is running
	lmpStopped : BOOL := TRUE; // true when machine is stopped
	lmpError : BOOL := FALSE; // true when machine has an error
	
	displayEMStop : BOOL := FALSE; // true when EM-Stopp (please relese) message is displayed on the controlpannel
	displayQuittierung : BOOL := FALSE; // true when Please Press me (Quittierung) is displayed on the controlpannel

        
END_VAR
[...]
```

The new variable may be added inside the `VAR_INPUT` and `END_VAR`


## 2. add variable in VAR

add a Variable in the `VAR` section of the ARDeviceAPI_t

>[!TIP]
> use the folowing name for the variable for ease of use: 
> ``` 
>_{name of vaiable}
> ```
> Where `{name of vaiable}` is replaced by the name of the variable in `VAR_INPUT`. 
>
> It is also recomended to use a comment i

This may look something like this:

```TwinCAT 
[...]
VAR
	// sent input (to notice changes in state)
	_lmpRunning : BOOL := FALSE; // true when mashine is running
	_lmpStopped : BOOL := TRUE; // true when machine is stopped
	_lmpError : BOOL := FALSE; // true when machine has an error

	_displayEMStop : BOOL := FALSE; // true when EM-Stopp (please relese) message is displayed on the controlpannel
	_displayQuittierung : BOOL := FALSE; // true when Please Press me (Quittierung) is displayed on the controlpannel

[...]
END_VAR
[...]
```

## 3. add in sendData an attribute

In the methode `sendData` add an attribute (`_WSRequestBiuilder.addAttributeBool(...)`) 

>[!TIP]
> It is recomendet for ease of use and debuggability to use as the attribute key the same name as used in the `INPUT_VAR` variable in step 1. 
>
> ```
> _WSRequestBiuilder.addAttributeBool('lmpRunning', lmpRunning);
> ```

This may look something like this:
```TwinCAT 
[...]
// add  attributes
_WSRequestBiuilder.addAttributeBool('lmpRunning', lmpRunning);
_WSRequestBiuilder.addAttributeBool('lmpStopped', lmpStopped);
_WSRequestBiuilder.addAttributeBool('lmpError', lmpError);

_WSRequestBiuilder.addAttributeBool('displayEMStop', displayEMStop);
_WSRequestBiuilder.addAttributeBool('displayQuittierung', displayQuittierung);
[...]
```

>[!IMPORTANT]
> add these attributes in the `sendData` methode. 
> `ARDeviceAPI_t.sendData()`

## 4. add in sendData an update from the VAR_INPUT variable to the VAR variable

Add this in the `sendData` methode. 

This lookes something like this: 
```TwinCAT 
[...]
// update states 
_lmpRunning := lmpRunning;
_lmpStopped := lmpStopped;
_lmpError := lmpError;

_displayEMStop := displayEMStop;
_displayQuittierung := displayQuittierung;
[...]
```

>[!IMPORTANT]
> add these attributes in the `sendData` methode. 
> `ARDeviceAPI_t.sendData()`

## 5. add detect new state in detectNewState

In the `detectNewState` methode (`ARDeviceAPI_t.detectNewState()`) add the following code: 

```TwinCAT
detectNewState := detectNewState OR ({lastState} XOR {newState});
```

The `{lastState}` is replaced by the variable created in step 2. 
The `{newState}` is replaced by the variable created in step 1.  

>[!TIP]
> if the recomended nameing is followed, the following code may be used: 
> ```TwinCAT
> detectNewState := detectNewState OR (_{variableName} XOR {variableName});
> ```
> The `{variableName}` can be replaced by the variable name from step 1. 

The code may look something like this: 
```TwinCAT 
[...]
// list all in parameters here
detectNewState := detectNewState OR (_lmpRunning XOR lmpRunning);
detectNewState := detectNewState OR (_lmpStopped XOR lmpStopped);
detectNewState := detectNewState OR (_lmpError XOR lmpError);

detectNewState := detectNewState OR (_displayEMStop XOR displayEMStop);
detectNewState := detectNewState OR (_displayQuittierung XOR displayQuittierung);
[...]
```

>[!IMPORTANT]
> make these changes in the `detectNewState` methode. 
> `ARDeviceAPI_t.detectNewState()`

## Done

Now the new input variable is added to the ARDeviceAPI_t.

# adding a new output variable

To add a new output variable, the ARDeviceAPI_t class must be eddited. This is very different than other interfaces in the system. These systems use a reister system or a subscribe & publish system. 

## 1. add variable in VAR_OUTPUT

This could look like this: 
```TwinCAT 
[...]
VAR_OUTPUT
	// output variables from ARDevice	
	testOut : BOOL := FALSE;
END_VAR
[...]
```

## 2. add if statement in checkKeyValue and update VAR_OUT value 

Add a new if statement in the `checkKeyValue` methode (`ARDeviceAPI_t.checkKeyValue()`). 

This may look something like this: 
```TwinCAT 
IF keyValuePair.key = 'testOut' THEN
	testOut := ConvertToBool(keyValuePair.value);
ELSIF keyValuePair.key = 'testOut2' then
        testOut2 := ConvertToBool(keyValuePair.value);
ELSE
	; // no other outputs
END_IF;
```

The key of the value is set in the if statement `keyValuePair.key = 'testOut2'`. The string defines the key. 
After that set the output of the variable created in step 1 to the `ConvertToBool(keyValuePair.value)`.

>[!IMPORTANT]
> If other datatypes are sent from the ARDevice like strings or numbers a new convertion function must be made. The `ConvertToBool(...)` function works only for `bool`

>[!IMPORTANT]
> make these changes in the `checkKeyValue` methode. 
> `ARDeviceAPI_t.checkKeyValue()`


