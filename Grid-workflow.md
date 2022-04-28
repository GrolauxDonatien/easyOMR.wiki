In this workflow, easyOMR is used to create the response grid that corresponds to a questionnaire that you manage separately.

1. Create a folder on your computer: this will be your easyOMR project folder.
2. Run easyOMR, Open a project and select your folder.

![Select type of project dialog box](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/customselect.png?raw=true)

3. Click on the `Edit...` button on the top right, and then on `2) easyOMR Grid`.

![Edit response grid](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/editgrid.png?raw=true)

4. Configure your response grid using the buttons, and click `Save`to finish.

![Response grid template](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/gridtemplate.png?raw=true)

5. A template PDF file is now created in the `template` folder of your project. You can zoom the image by using Control+the mouse wheel. Print a copy for each student, let them pass the test, and scan the results. 
6. There is now also a `scans` folder in your project folder: put all the scan files there. The supported file formats are: "bmp", "pbm", "pgm", "ppm", "sr", "ras", "jpeg", "jpg", "jpe", "jp2", "tiff", "tif", and "png".

7. Click on the scans tab, and the button `Click here to proceed...`

![Manual scans correction](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/scans.png?raw=true)

8. After a while, the scans appear on the left side of the window. By default, only the problematic scans are displayed, but you can change that by changing the filters at the top of the window. The top-right toolbar enables defining the corners of the scan, which group/page it belongs to, change every ambiguous boxes (they are in blue) to either untick or tick, and save your corrections. You can also click on any box in the scanned image to toggle between ticked and unticked. Tip: you can also save your corrections by pressing Control+S, which also selects the next scan needing correction.

![Export](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/exportnomoodle.png?raw=true)

9. When all scans are corrected, click on `Export`, then on `Export scans for Moodle import, zip format` and let it run for a short while. When finished, in the `export` folder of your project, there will be one or more zip files. They contain cleaned versions of the scans which you can then import back into Moodle instead of the real scans. Moodle will recognize them with no more manual correction needed, and grade them as configured by your quizz.