1) Include the library  
Place the script next to the WootingAHK `Lib` folder and include the library:  
`#include Lib\WootingAHK.ahk`  

1) Instantiate the WootingAHK library  
You only need to do this once, no matter how many keys you subscribe to  
`Wooting := new WootingAHK()`  

You now have a [WootingAHK Object](WootingAHK-Object) which can be used to add keys, set RGB values etc
