# About
The WootingAHK object serves as the interface between you and the WootingAHK library.  
If you are primarily using input only, you will generally only be interacting with this to create new [WootingKey objects](WootingKey-Object). You can create a WootingKey if you only want to use RGB, but the same functionality could be obtained simply by passing the ScanCode of the key to the corresponding function of the WootingAHK object  

## Creating WootingKey objects (Analog / Digital Input)

### AddKey
Creates a new [WootingKey object](WootingKey-Object)  
`wootingKey := new Wooting.AddKey(<Scan Code>)`  
**Scan Code:** The Scan Code for the key. This can be obtained from key name using AutoHotkey's `GetKeySC()` function.  
eg to create a WootingKey for the F1 key: `wootingKey := new Wooting.AddKey(GetKeySC("F1"))`  
Note that while the AddKey function returns a WootingKey object, the WootingKey is also stored in an array called `WootingKeys` on the WootingAHK object, indexed by Scan Code.  
For example, to turn off blocking for all WootingKey hotkeys (say you are going into a chatbox and want to be able to type), you could use:  
```
for scanCode, wootingKey in Wooting.WootingKeys {
   wootingKey.SetBlock(false)
}

```

## RGB API
### SetKeyRGB
Set a specific key to a colour  
`SetKeyRgb(<Scan Code>, <Red>, <Green>, <Blue>)`  
eg `Wooting.SetKeyRgb(GetKeySC("F1"), 255, 0, 0)`  

### ResetKeyRGB
Reset key to it's default colour, as set by the Wootility  
`ResetKeyRgb(<Scan Code>)`  
eg `Wooting.ResetKeyRgb(GetKeySC("F1"))`

## Misc
### Dispose  
Cleanly exit the library, and reset the keyboard RGB  
`Dispose()`  
eg `Wooting.Dispose()`  
