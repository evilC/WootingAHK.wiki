# About
The WootingKey object's primary function is to assist in subscribing to analog and digital values for keys, and altering settings.  

# Chaining
Because there are so many combinations of ways you may want the library to handle keys for you (eg You may want to handle the hotkeys yourself, you may only want it to handle analog values), WootingKeys are modular in what they can do.  
Thus, in order to get done what you want done, you may need to call multiple functions on the same WootingKey object.  
To make this easier, WootingKey functions are "Chainable" - they return the WootingKey object itself, so you can then call another function on the returned object.  
`wootingKey := Wooting.AddKey(GetKeySC("A")).SetBlock(true).SetHotkey(true)`  
With AHK, you can also span a command over multiple lines if the next line begins in punctuation, which `.` is, so we can put chained functions each on a separate line for code readablity, and also to allow easy commenting out of a line, like so:  
```
wootingKey := Wooting.AddKey(GetKeySC("A"))	; Returns a WootingKey
		;.OnAnalog(Func("AxisChanged"))	; Commented out
		.SetBlock(true)			; Returns the same WootingKey
		.SetHotkey(true)		; Returns the same WootingKey
```

# Digital Input  
You may wish to subscribe to normal non-Wooting keyboard input - this is achieved using AutoHotkey hotkeys. 
Even if you do not wish to receive notification of key presses via AHK (You can, after all, infer a key press from a change in analog values), you may need this functionality (eg to block a key while in a certain app, to stop the game from seeing the keyboard key get pressed).  

## OnDigital
Specifies the function to call when digital input occurs.  
Returns the WootingKey object.  
`OnDigital(<Callback := 0>)`  
eg  
Call `MyFunc` when the key state changes: `wootingKey.OnDigital(Func("MyFunc"))`  
Turn off digital notifications: `wootingKey.OnDigital()`  

Note that this does not turn on the hotkey, see `SetHotkey` below.

When the function is fired, it is passed the new state of the key, `0` for released, `1` for pressed:
```
MyFunc(value){
	; value holds new value of key
}
```  

## SetBlock
Turns on or off blocking for the Hotkey.  
Returns the WootingKey object.  
`SetBlock(<True / False>)`  
If you just wish to block a key and not receive notification of digital state change, you do not need to use `OnDigital`, you can just use `SetBlock`.  
Note that some games or applications will require the script to be running as admin in order for the block to work.  
In this instance, if you want to avoid UAC popups every time you run the script, use [RunAsTask].(https://www.autohotkey.com/boards/viewtopic.php?t=4334)  

## ToggleBlock
Toggles the blocking state of the hotkey.  
Returns the WootingKey object.  
`ToggleBlock()`  

## SetWinTitle
Makes the hotkey only take effect (Both digital updates and blocking) in a certain application.  
Returns the WootingKey object.  
`SetWinTitle(<WinTitle>)`  
eg `wootingKey.SetWinTitle("ahk_class Notepad")`  
**WinTitle:** An AHK [WinTitle](https://autohotkey.com/docs/misc/WinTitle.htm) string eg `NameOfSomeWindow` or `ahk_exe SomeGame.exe`  

## SetHotkey
Turns on or off the hotkey (Blocking, if enabled, would apply at this point).  
Returns the WootingKey object.  
`SetHotkey(<True / False>)`  
eg, to turn the hotkey on: `wootingKey.SetHotkey(true))`  

## Blocked
Returns the current state of hotkey blocking.  
`Blocked()`

## HotkeyEnabled
Returns the current hotkey state (True - enabled, False - disabled).  
`HotkeyEnabled()`  

## AnalogState
Returns the current state of analog input (0 .. 255).  
`AnalogState()`  

## DigitalState
Returns the current state of digital input (0..1).  
`DigitalState()`  