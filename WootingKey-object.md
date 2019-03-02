# About
The WootingKey object's primary function is to assist in subscribing to analog and digital values for keys, and altering settings.  

# Chaining
Because there are so many combinations of ways you may want the library to handle keys for you (eg You may want to handle the hotkeys yourself, you may only want it to handle analog values), WootingKeys are modular in what they can do.  
Thus, in order to get done what you want done, you may need to call multiple functions on the same WootingKey object.  
To make this easier, WootingKey functions are "Chainable" - they return the WootingKey object itself, so you can then call another function on the returned object.  
`wootingKey := Wooting.AddKey(GetKeySC("A")).SetBlock(true).SetHotkey(true)`  
With AHK, you can also span a command over multiple lines if the next line begins in punctuation, which `.` is, so we can put chained functions each on a separate line for code readablity, and also to allow easy commenting out of a line, like so:  
```
wootingKey := Wooting.AddKey(GetKeySC("A"))	; Create a WootingKey for the A key using the Scan Code
		;.OnAnalog(Func("AxisChanged"))	; (Disabled) Call the Function "AxisChanged" and pass it Analog value
		.SetBlock(true)			; Enable blocking for the hotkey
		.SetHotkey(true)		; Turn on the hotkey
```

