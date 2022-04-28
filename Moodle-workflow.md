When used in conjunction with Moodle Offline Quizz, easyOMR replaces the manual correction of the scanned forms.

1. In Moodle, create an Offline Moodle Quizz, set up questions, and download and save the response grid PDF file.

![Moodle grid](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/moodlegrid.png?raw=true)

2. Print a response grid for each student, let them fill their responses, and scan the results.

![Project folder structure](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/projectfolders.png?raw=true)

3. Create a folder on your computer: this will be your easyOMR project folder.
4. Inside this folder, create a sub-folder `template` and put the response grid PDF file in it.
5. Optionally, export the list of enrolled users to an Excel spreadsheet and put it also in the `template` sub-folder. To achieve this, in Moodle, Go to the course and click Grades and then Export and then Excel spreadsheet. With this information, easyOMR will display the names of the students corresponding to the id number found on each scans.
6. Inside the project folder, create a second sub-folder named `scans` and put all the scans file there. The supported file formats are: "bmp", "pbm", "pgm", "ppm", "sr", "ras", "jpeg", "jpg", "jpe", "jp2", "tiff", "tif", and "png".
7. Run easyOMR, Open a project and select your folder.

![Project folder structure](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/template.png?raw=true)

8. easyOMR recognizes the PDF template automatically. Click on the scans tab, and the button `Click here to proceed...`

![Project folder structure](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/scans.png?raw=true)

9. After a while, the scans appear on the left side of the window. By default, only the problematic scans are displayed, but that can be changed by using the filters at the top of the window. The top-right toolbar enables defining the corners of the scan, which group/page it belongs to, change every ambiguous boxes (they are in blue) to either untick or tick, and save your corrections. You can also click on any box in the scanned image to toggle between ticked and unticked. Tip: you can also save your corrections by pressing Control+S, which also selects the next scan needing correction.

![Project folder structure](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/export.png?raw=true)

10. When all scans are corrected, click on `Export`, then on `Export scans for Moodle import, zip format` and let it run for a short while. When finished, in the `export` folder of your project, there will be one or more zip files. They contain cleaned versions of the scans which you can then import back into Moodle instead of the real scans. Moodle will recognize them with no more manual correction needed, and grade them as configured by your quizz.