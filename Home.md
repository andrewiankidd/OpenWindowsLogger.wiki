# Welcome to the OpenWindowsLogger wiki!

### Overview:
While doing some performance testing, I needed a tool which could accurately log the time in-between clicking a button, and the child form being spawned + ready. I couldn't find anything that did everything I needed, so DIY was the only option.

### Usage:
The basic workflow is to Launch OWL and it will generate an empty log file, from there you can enable logging and perform whatever test needs to be tracked. OWL will continuously log and timestamp all mouseclicks and open windows until disabled. This makes it possible to detract the time difference between the mouseclick and the new window spawning.

### Extended Usage
There are some extra features for usability, they are:

1. **Filter Existing Windows**         
   Enabling this option tells OWL to take a note of all windows that are currently open when logging is first enabled. It can then compare against that list on every refresh/iteration, and will not log any of these windows. The main idea behind this feature is to ignore any non-related always on programs like Skype or Outlook

2. **External Filter List**
   Enabling this option tells OWL to take not of all manually entered window titles, which can then be compared against during logging iterations. This probably won't need to be used in conjunction with Filter Existing Windows, but is better for edge cases where you're keeping track of multiple windows but don't want to do a mass ignore.

3. **Auto Open Log**                        
   This one is pretty simple, it just executes the log file when logging is stopped. The system itself will handle which program to use to open the text file, so it should open with the default/assigned software.

4. **Suppress Duplicates**                    
   When a window is logged it is added to the filter, to prevent it being listed multiple times


### Command Line
**command** "/T":

  Sets time out in seconds


**command** "/L":

  sets log path


**command** "/K":

  shoud log keys? (true|false)


**command** "/H":

  shoud output html? (true|false)


**command** "/F":

  shoud filter existing windows? (true|false)


**command** "/E":

  shoud use filter.txt? (true|false)


**command** "/A":

  shoud should open log automatically (true|false)


**command** "/S":

  shoud suppress duplicate entries (true|false)