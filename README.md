# LoMoH V2 | Disable Admin Extensions
A ChromeOS exploit that allows you to automatically disable all extensions including admin force-installed extensions. 

## Notes: 
- lightspeed Filter blocked "ixl.com/securetest" link, but the exploit should still work with Lightspeed extensions 
- easy to perform but you need certain requirements
- tested and works on any version of the Lockdown Browser extensions
- tested only with the Lockdown Browser extension
- wifi and policy restrictions will still be blocked
- doesn't work on iBoss nor FortiClient
- if you get a respondus error, do steps again, this a timing based exploit

## Important Note: 
- This exploit is **NOT** a GUI panel exploit to manage extensions like Ingot, this will auto-matically disable all extensions, including other Lockdown Browser extensions (just note, if other Lockdown Browser extensions you have installed get disabled, you cannot open any tests of that type of Lockdown Browser extension) 

## Requirements: 
- Lockdown Browser Extension (IXL, School City, Collegeboard, etc)
- A test for you to open 

## Steps: 
1. Go to your testing url. 
2. click the open or launch test button, but right before the test launches immediately close out of the browser "ctrl+shift+w". 
3. open up your browser. 
- All extensions should be disabled. 

### to check: 
- Go to "chrome://extensions". 

### Test URLs for the Lockdown Browser Extension: 
- IXL: "ixl.com/securetest". 
- SchoolCity: assign by a teacher. 
- AP Classroom/Collegeboard: assign by a teacher. 

### To Re-enable extensions: 
- Restart computer, opening the test and closing won't enable them again. 

Credits: 
2pro12342 | Github 
