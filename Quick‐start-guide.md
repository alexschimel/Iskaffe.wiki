Written for Iskaffe 0.3.2 (**WRITING IN PROGRESS**)

# Introduction

This quick-start guide presents a standard workflow for _Iskaffe_, using the main tools in the order they are supposed to be used. 

For more information and additional features, see the [User Guide](https://github.com/alexschimel/Iskaffe/wiki/User-Guide).

The standard workflow is:
1. Choose folder of raw data files
2. Convert files
3. Load converted files
4. Grid lines
5. Examine data
6. Analyze lines
7. Import or draw survey limits
8. Analyze survey
9. Export results

# Standard workflow

## 1. Choose folder of raw data files
Choose the folder containing the raw data files you want to import by clicking on the folder buttton in the top-left of the `Raw files` tab.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/c6daa273-8d56-4105-a10c-de44339a5bbb)

The supported files in the folder get listed below. The normal-font light gray indicates that they have not been converted yet.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/1a408bc4-02b9-4d82-b2ac-e3c969f3ca97)

## 2. Convert files
Choose the files to select by cliking on the box corresponding to each file.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/26206bc6-a2fb-423c-9878-19f1780db31a)

Click on the `Convert` button to convert the selected files.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/647751fc-11ed-4ce6-aa85-91f4eca4c4ab)

You can follow the progress of the conversion process on the accompanying console. In a general manner, you can follow the progress of any progress in the accompanying console.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/ade3d550-2851-4f14-9e52-05b6f04240d5)

When the conversion is complete, the converted files now show in the list in bold-font black.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/1ccfef29-670e-4ed6-bac4-12f136c17a83)

## 3. Load converted files
Choose the converted files to load by cliking on the box corresponding to each file.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/f3097d44-9233-4c16-8756-2120fb996376)

Click on the `Load` button to load the selected converted files.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/cce0f3cb-b517-44f0-9227-e39ca4d70e1e)

When the loading is complete, the loaded files now show in the list in bold-font green. The loaded lines also show on the `Map view` on the right with:
* vessel navigation (in black)
* start (triangle) and end of file (segment)
* approximate coverage (light colored polygon)

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/1cd82511-63c4-49ce-bffc-c7c57b73131f)

## 4. Grid lines
From the `Process` tab, grid all lines by specifying the desired grid size (in m) and clicking on the `Grid` button.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/11952752-740f-4ad9-a66e-1da67854f9a9)

When gridding is complete, the backscatter grids show on the `Map view`, replacing the lines coverage.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/2f49eebc-bf7a-4fa0-b3dd-c68041660636)

## 5. Examine data
Other data types were gridded in the process. They are available from the `Gridded data displayed` drop-down menu.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/f5caa096-36ed-48e5-bd2f-1a2a57faeb62)

You can visualize bathymetry...

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/215fcefe-8540-462c-a38a-3f7760218b31)

...slope...

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/8938bc58-c1d2-40a2-8a61-cd270afb5985)

... and acquisition mode.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/4f5915aa-5520-4b85-860c-f730891619e8)

When visualizing acquisition mode, click on the colour bar on the right side to show the list of modes.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/23fe9325-3a93-45aa-8a24-4ab90db057ff)

The modes show in a pop-up window, broken down in two parts: the parameters that are constant in all loaded lines, and those that are variable.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/389fa14f-84f7-494b-8f5e-972a83afaa85)

## 6. Analyze lines
From the `Process` tab, `Line processing` section, click on the `Analyze` button to run the line analysis.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/1df23dfe-2943-4ad0-a7ab-020bffcaf166)

Line analysis show the bad soundings (in yellow) and the bad pings (in red).

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/5afb6863-4dc3-43e8-8425-85921567b40b)

## 7. Import or draw survey limits
From the `Process` tab, `Survey processing` section, click on the `Draw` button to draw survey limits on the `Map view`.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/fe4b13e4-d9a9-4303-a958-4140bec7fa86)

Left-click on the `Map view` to add vertices...
![image](https://github.com/alexschimel/Iskaffe/assets/8197102/c9b37003-7c23-4eaf-aba9-da877385b3d6)

Double-click to add the last vertex.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/d948b751-80cb-45b7-8a02-42ae7bcad66a)

## 8. Analyze survey
From the `Process` tab, `Survey processing` section, click on the `Analyze survey` button to run the survey analysis.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/75a8f2f9-a858-4a30-831d-780f24fc6b1d)

Survey analysis show the cells within the survey limits that do not contain soundings (in purple).

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/074dabed-23d5-43c0-bd44-270e86efd019)

## 9. Export results
From the `Process` tab, `Survey processing` section, click on the `Export survey analysis` button to export all results.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/d3ccd856-6282-45a0-ba74-e80b21f86e45)

The results exported include:
* The list of modes and results of the line analysis for each line (as a text file).
* The raster of cells with missing data resulting from the survey analysis (as a geotiff).

# Batch processing

Batch processing tools allow running some of the processes without converting/loading/visualizing the files in Iskaffe. This removes and memory restrictions and allow running the process on an unlimited number of files.

## 1. Batch parameter change tracking (_Kopp_)

_Kopp_ finds all parameters in a list of files and track their changes. 

From the `Menu` bar at the top, select `Tools`, then `Batch processing`, then `Parameters analysis (Kopp)`.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/4694fba1-1d4d-4f80-a9ab-de21d8d249aa)

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/870c8317-6051-4141-8ee9-6562c0867a8b)

## 2. Batch line analysis

The bacth line analysis runs the same line analysis algorithm as described previously. 

From the `Menu` bar at the top, select `Tools`, then `Batch processing`, then `Line analysis`.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/f6cc86f5-baa7-4f7e-b1bc-883659ce7bdc)

# Conclusion

For more information on each of those features, and additional features, see the [User Guide](https://github.com/alexschimel/Iskaffe/wiki/User-Guide)
