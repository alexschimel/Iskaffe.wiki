Written for Iskaffe 0.3.2 (**WRITING IN PROGRESS**)

# 1. Introduction
## 1.1. Formats supported

* Kongsberg .all
* Konsgberg .kmall

## 1.2. Memory/speed limitations

To use Iskaffe, you need to first convert the raw data files, and then load those converted files in the program.

Converted files are saved on your drive, in the same location as your raw data, in a “Coffee_files” folder. There in one subfolder per converted file. You are only limited by your drive capacity here. This may take a lot of space eventually if you convert a lot of data, but you can simply delete the "Coffee_files" folder whenever you need. Or you can delete the individual subfolders for each file you don't want to keep.

Loading converted files takes up space in your system's live memory, so you will be limited by your machine’s RAM capacity about how many files you can load at a time. I will try to eventually provide estimates of how much data one can hope to load at a time, but that will also depend on your system. In the meantime, you can try yourself: if the software gets very slow or crashes, that was too much! My fault for coding without thinking about this limitation, and now it will take a while to change how my code manages data to overcome this. I’ll get around to it eventually but it will take a while.

Conversion takes much longer than loading, so you may find it useful to just convert everything first, when you are not using the software, and then later load whichever files you want to look at.

Last note: as I develop new features for CoFFee/Iskaffe, I may need to change the format of the converted data (usually, to convert more datagrams). If there is no more backward compatibility between a new version of Iskaffe and old converted data, Iskaffe will no longer recognize converted files as "converted" and you will need to re-convert them.

# 2. `Raw files` tab

You convert raw data files and load converted files from the Raw files tab.

In the raw files tab:
* Files in  $\textcolor{gray}{\textsf{normal gray}}$ are not converted yet
* Files in **$\textcolor{black}{\textsf{bold black}}$** are converted but not loaded
* Files in **$\textcolor{green}{\textsf{bold green}}$** are converted and loaded

You can use the “Convert” button to convert files that are not converted yet, or re-convert files that are already converted.

You can use the “Load” button to load converted files. If you try to load unconverted files, Iskaffe will let you know that they need to be converted before being loaded.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/64fb1310-4931-4926-a479-ae71353aae74)

To select which files to convert/load, simply check the corresponding boxes. You can right-click to "select all", "deselect all", "inverse selection" or "selected converted files only".

If there are multiple modes among all loaded lines, you will receive a warning at this stage.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/779b681d-bf8d-466c-a908-7171632b2f58)

# 3. `Loaded lines` tab

Loaded lines are also listed in the Loaded lines tab. This separation of the Raw files tab and Loaded lines tab allows you to load lines from multiple folders at ease.

Here you can unload lines by right-clicking on lines, and choose "Unload selected lines" from the context menu.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/da593eaf-8f5e-45d8-a237-3d3d6fe0d30d)

From the context menu, you can also reorder the lines (for now only chronologically).

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/edd881cb-2117-45c0-9cea-363a59407bed)

# 4. `Process` tab

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/d72ef5c9-7569-439e-b053-c66fa650bced)

## 4.1. `Line processing` section

### Gridding

Set the grid size and click on "Grid"

- (coverage)
- Bathymetry
- Slope
- Modes

When displaying the modes, you can click on the colour bar on the right side to get a popup window for a description of each mode. A bit better to read than in the “analysis results” section.

### Line analysis

After clicking “Analyse”: 
* The yellow stars represent soundings flagged as invalid in the system.
* Not showing on your data are “bad pings” when you have them. They show as red lines. 

I am still developing this “bad pings” algo to try to be more consistent across all sonar models, but for now a ping is flagged as “bad” if:
* It has more than 10% of bad soundings, OR
* It has more than 50% of the soundings experience a drop of more than 3dB compared to the average level in the 10 previous pings.
  * This part of the algo may be tripped if the seafloor type changes perpendicular to the direction of surveying.

Since it is under development, no need to pay too much attention to this, but it will give you an estimate of the rate of weather dropouts so that could be good feedback for you and us. In my experience so far with the data I have tried, when you reach about 1% of bad pings, it usually means the conditions are quite bad for surveying. It would be good to see which number you get when you decide to stop surveying, and if those results stay consistent over time.

## 4.2. `Survey processing` section

All the “analyse survey” does for now is finding cells that are not covered with data within the “survey limits”. Eventually, I will get it to figure which cells have bad data too. Because the bad pings in the “line analysis” completely ignores if you have acquired good data over bad data.

## 4.3. `Display` section

When you hover the cursor over Map view, the location of the cursor (in the local UTM projection) are shown in the bottom part of the `Display` section of the `Process` tab. This information will change with mouse movement.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/35e8720c-49cf-43e0-a23d-3b74c8c57cb9)

If you click on the navigation line, the location of the cursor at the time of the click, the line that was clicked on, and the depth at this location are shown in the upper part of the `Display` section of the `Process` tab. This information will stay on the screen until you click somewhere else on the map, allowing you to copy this information.

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/91fb6996-8115-4f5b-a0f4-1ece58766f2e)

## 4.4. `Analysis Results` section

# 5. Map view

In the top-right corner of the Map view, there is a toolbar with icons for common interactions: Pan, Zoom-in, Zoom-out, and restore view (zoom-all-the-way-out).

![image](https://github.com/alexschimel/Iskaffe/assets/8197102/2a68a998-42b8-4270-a894-a653fa59d3e7)

# 6. Menu bar

## 6.1. Tools/Batch processing

These two tools allow running the “parameter change analysis” and the “line analysis” (aka % bad soundings and % bad pings) on a folder of raw data without loading them in Iskaffe, aka without overloading the memory. 

So you should be able to run these tools on an unlimited number of files (provided there are no issues in the data reading and application of the algorithm).

Both tools work the same: specify the folder of raw data, specify the file to contain the results, and let run.
