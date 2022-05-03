In this workflow, easyOMR provides a Word template document. Edit this document to mix the questions and response boxes to be later recognized by easyOMR. Grading is performed by using an Excel spreadsheet.

1. Create a new, empty folder on your computer: this will be your easyOMR project folder.
2. Run easyOMR, Open a project and select your folder.

![Select type of project dialog box](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/customselect.png?raw=true)

3. Click on the `Edit...` button on the top right, and then on `3) Mixed document`, then on `Continue`.

![Word template](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/wordtemplate.png?raw=true)

4. A custom Word template was created in the `template` folder inside your project folder. While easyOMR does not directly support Word documents, it does support the PDF file format, and uses that instead.


![Word template](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/word.png?raw=true)

5. Use Word to edit the custom template. When done, export the file to PDF (either using Save As... and selecting the PDF file format, or printing your document using the Microsoft PDF virtual printer).

![Edit box groups](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/editboxgroups.png?raw=true)

6. Back in easyOMR, the `Edit...` button in the `Template` tab brings an editor where you can change the grouping of the boxes that create individual questions, if needed.

7. When finished, print a copy for each student, let them pass the test, and scan the results. There is also a `scans` folder in your project folder: put all the scan files there. The supported file formats are: "bmp", "pbm", "pgm", "ppm", "sr", "ras", "jpeg", "jpg", "jpe", "jp2", "tiff", "tif", "png", and "pdf".

8. Click on the scans tab, and the button `Click here to proceed...`

![Manual scans correction](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/wordscans.png?raw=true)

9. After a while, the scans appear on the left side of the window. By default, only the problematic scans are displayed, but that can be changed by using the filters at the top of the window. The top-right toolbar enables defining the corners of the scan, which group/page it belongs to, change every ambiguous boxes (they are in blue) to either untick or tick, and save your corrections. You can also click on any box in the scanned image to toggle between ticked and unticked. Tip: you can also save your corrections by pressing Control+S, which also selects the next scan needing correction.

![Export](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/exportnomoodle.png?raw=true)

10. When all scans are corrected, click on `Export`, then on `Export Excel`. 

![Excel Scans sheet](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/excelscans.png?raw=true)
![Excel Corrections sheet](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/excelcorrections.png?raw=true)
![Excel Points sheet](https://github.com/GrolauxDonatien/GrolauxDonatien/blob/main/easyOMRScreenshots/excelpoints.png?raw=true)

11. A `results.xlsx` file has been created in the `export` folder of your projet. In Excel, this worksheet contains three sheets:
> * `Scans` contains the responses raw data.
> * `Corrections` allows grading the responses. For each question, all combinations met in the actual responses from the students are presented. You must provide the grading for each response.
> * `Points`: based on your inputs from the `Corrections` sheet, a grade is computed automatically for each student.
If the grading system provided in this Excel file does not suit your needs, just keep the raw data and delete the other sheets, then implement whatever grading system you need.