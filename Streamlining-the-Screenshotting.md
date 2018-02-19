# Streamlining the Screenshot 
_Various screenshot methods, and automating the transfer process between dom0 and VM's in Qubes OS._

***

## Basic use
Put each cited code you may need, in a script located in dom0, typically in $HOME/, and keybind it in dom0. Remember to make them executable, chmod +x /path/to/script.sh. Also remember to change AppVM to the VM you want to send the screenshots to. The screenshots can be found in the QubesIncoming directory, in any receiving AppVM.

**Screenshot & Transfer - Fullscreen, including other monitors**
```
mv "$(xfce4-screenshooter -fo ls)" ~/Screenshots
 ( sleep 3 )
qvm-move-to-vm AppVM ~/Screenshots/screenshot_*
```

**Screenshot & Transfer - Snapshot of active Window**
```  
mv "$(xfce4-screenshooter -wo ls)" ~/Screenshots
 ( sleep 3 )
qvm-move-to-vm AppVM ~/Screenshots/screenshot_*
```

**Screenshot & Transfer - Snapshot by selected Screen-region**
```
mv "$(xfce4-screenshooter -ro ls)" ~/Screenshots
 ( sleep 10 )
qvm-move-to-vm AppVM ~/Screenshots/Screenshot_*
```

***


## Special adjustments
**Screenshot & Transfer - Snapshot by selected Screen-region, expanding time to carefully select region**
```
mv "$(xfce4-screenshooter -ro ls)" ~/Screenshots
 ( sleep 20 )
qvm-move-to-vm AppVM ~/Screenshots/Screenshot_*
```


**Screenshot & Transfer - Sending to a different AppVM**
> The idea here is to keybind different AppVM's, which you use frequently. You can minimize confusement of having many keybinds by introducing a common mindlogic-system for your keybinds. For example, shift+w+printscreen, for your work AppVM, and shift+s+printscreen for your Study AppVM. Suggestion here is to modify this logic to your own needs. It's suggested to only use this approach for AppVM's you use screenshots in very often. You can use one of your frequently used AppVM's as a basis for other less frequent used AppVM's to transfer a screenshot to when needed. Don't go overboard with keybinds you can't memorize, start small, expand as you finish memorizing keys and only if your expands.

**Tip:** Keybind the file-manager where your files arrive. It may be a good idea to have VM that also has other frequent purposes for file-management tasks, if possible. 


***

## Deeper details & thoughts.

- The mv "$()" part of the script serves as a function to remove "save as" and instead auto-save with the name screenshot_+date+timestamp. _The credit for this very handy fix goes to unknown person on the internet, I do not remember where I found this fix in the past._

- Never remove the -o attribute if you want the mv "$() part of the script working.

- The first line decides where to save the screenshot, and the third line pulls the screenshot from this location. By narrowing down an empty folder specifically this use-case, you avoid false positive transfers, although those are unlikely in dom0 anyway.

- The screenshot_* part, will move any files or folders beginning with screenshot_*, at the given address location. If you got older screenshots there, then they will also be moved. This should not be a big problem though, if you only use these scripts and keep the folder empty.

- If the sleep timer is too short, for example if your system is burdened by heavy work and is hanging, or you need longer time to select a region, then you may want to consider a longer sleep timer. It may however not always fix a hanging system, for example if the CPU hypothetically decides to do other more important work faster, and leaves your script hanging until it's done. Generally most systems are powerful enough not to hang on most normal use-cases though, but it's probably a good idea to use at least 2-3 seconds sleep as a minimum before the third line transfer is initiated. Also, a timer that is too long may be counter productive in user-friendliness, especially if you did a mistake in region selection, and you want to take a new region screenshot. Be mindful of the sleep timer, though generally it shouldn't be a problem. Generally this is mostly a confusion issue, since even if this issue happens, the next time you take a screenshot, it'll pull both screenshots over, or do nothing if an earlier screenshot pull already pulled the extra screenshot.