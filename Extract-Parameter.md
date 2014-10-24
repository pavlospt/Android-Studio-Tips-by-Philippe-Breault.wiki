This is a shortcut to extract a parameter without going through the refactoring menu.

This thing is useful when you realize that a method could be generified by extracting one part as a parameter. The way it works is that it will take the current value, make it a parameter and copy the old value as the parameter for each caller.

Additional tip:
  - You can also keep the original method and have it delegate to the new one by ticking the "delegate" box.

Shortcut (Menu):
 - Mac: **Cmd+Alt+P**
 - Windows/Linux: **Ctrl+Alt+P**

![](https://lh6.googleusercontent.com/-056PKjDxw7U/VEjoRXblk9I/AAAAAAAAOXo/DWOEUMikWMU/w474-h263-no/52-extractparam.gif)