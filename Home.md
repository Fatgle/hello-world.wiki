Regestry Tree
=============
Some Sentence
--
> malware often modifies to ensure it will load each time the computer reboots or the user logs in

Need checking entries 
--
#### Run
>Check the “Run” Key in the registry for any suspicious entries ####
1. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run]
2. [HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run]
3. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunServices] 
4. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunServicesOnce]
5. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run]
6. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce] 
7. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run] 
8. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce]
9. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunServices] 

#### StartUp
>Anything over here execute when you start up your computer 

1. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders] 

2. [HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders] 

3. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\explorer\User Shell Folders] 

4. [HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\explorer\Shell Folders] 

> These reg keys will basically spawn your programs, as you can see this is very dangerous because these keys are very used by viruses and Trojans.

1. [HKEY_CLASSES_ROOT\exefile\shell\open\command] @="\"%1\" %*" 
2. [HKEY_CLASSES_ROOT\comfile\shell\open\command] @="\"%1\" %*" 
3. [HKEY_CLASSES_ROOT\batfile\shell\open\command] @="\"%1\" %*" 
4. [HKEY_CLASSES_ROOT\htafile\Shell\Open\Command] @="\"%1\" %*" 
5. [HKEY_CLASSES_ROOT\piffile\shell\open\command] @="\"%1\" %*" 
6. [HKEY_LOCAL_MACHINE\Software\CLASSES\batfile\shell\open\command] @="\"%1\" %*" 
7. [HKEY_LOCAL_MACHINE\Software\CLASSES\comfile\shell\open\command] @="\"%1\" %*" 
8. [HKEY_LOCAL_MACHINE\Software\CLASSES\exefile\shell\open\command] @="\"%1\" %*" 
9. [HKEY_LOCAL_MACHINE\Software\CLASSES\htafile\Shell\Open\Command] @="\"%1\" %*" 
10. [HKEY_LOCAL_MACHINE\Software\CLASSES\piffile\shell\open\command] @="\"%1\" %*" 
11. The key should have a value of Value "%1 %*", if this is changed to "server.exe %1 %*", the

libregf execution results
--
![](https://i.imgur.com/aLJhOCi.png)

![](https://i.imgur.com/VgyIDrZ.png)

