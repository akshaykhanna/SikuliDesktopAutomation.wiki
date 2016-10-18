> Welcome to the Sikuli Desktop Automation wiki!

# Files and there content

**sikuli-java.jar** : Java sikuli library to carry out image based automation. Searches a particular image snippet on whole screen (screenshot of current screen) and performed desired keyboard or mouse events.

**execute.bat ** : batch code to compile and run java file on pressing enter

**PlayYoutubeVideo.java** : Code to open recycle bin

**SikuliCodeSnipets.java** : Code snippets & my custom create methods for automation. 
* Imports required for sikuli, logger & file processing.
* Create and manage logger.
1. **fetchInput1AndInput2FromFile()** :Fetch two multiple inputs from file.
2. **checkWhetherCertainThingIsThereOrNot()** : /Try to search for image for 3 times(c=2) and if not found then set resolveFlag false, close further process for that line of input and break.
3. ** trialsManager()** : Increase trials every time and timeout after given number of trials.
4. **typeOnImage()** : Search of image infinitely and type on image when found.
5. **clickOnImage()** : Search of image infinitely and click on it when found.
6. ** rightClickOnImage()** :  Search of image infinitely and right click on it when found.
