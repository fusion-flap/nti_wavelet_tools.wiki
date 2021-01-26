# 2020.07.08.
1. The functionality of the calculation (main) window will and with loading and saving the processed signals and initializing plotting windows.
1.a. Plotting of supposed end result (spectrogram/mode number) in an unoptimized raw format could be plotted into the calculation panel.
2. Two or more plotting windows should be enabled.
3. Plotting windows should contain setters for all the relevant plotting options.
4. All issues discussed and updated.
5. Spectrogram calculation example routine to be added to issue #17 by @poloskeipeter.



# 2020.07.17.
1. Load and save processed data function was implemented, with basic functionality, but might need to be made a precise.
2. Current main GUI has been restructured, suggesting strong separation from signal processing and customized plotting.
3. Spectrogram calculation example has been added.
4. Input parameter validator example has been found, to be implemented.


- #26 Data structure might need restructuring. At the initialization of the self.data, it should be declared as a dictionary (or class), which should be later filled up. Should be compatible with load_raw_signal, and load_processed_data. 
- #26 Defining a data class, if a specific variable is updated clear rest of the variables. >> to be checked.
- Load signal exception handling might cause freezing of the program.
- Python memory handling might be problematic, to be discussed.
- regexp definition >> maybe it would be nice to handle scientific notation
- modenumber calculation with high priority!
- modenumber plotting with cursor displaying modenumber

# 2020.07.24.
1. Regular expressions have been implemented & pushed back to the repo.
2. Discuss what kind of input should be allowed at specific lineEdits.
3. Pre-calculation input check could be kept as an option for more sophisticated input check (e.g.: not to run out of memory)

- rational numbers could start with zeros! 
- int regular expression renaming to pos_int
- sampling freq - Q, step - N+, window length - Q, freq.res - N+, order - Q (to be revised once we will have a cwt function), mode_cal_avg - Q, mode_cal_range - Q, mode_cal_step - Q 
- Discret scale -> rename to scale resolution
- PG: coloring of modenumber figures - combination somehow of fitting residuals, signal energy and coherence?

# 2020.08.07.
1. Regular expression checks implemented, reviewed.
2. Data object will be written by Marci. Properties can be based on `datablock` in https://github.com/fusion-flap/nti-wavelet-tools/blob/master/nti_wavelet_gui.pro
3. A meeting should be organized with FLAP people sometime in the 1-4 September range by Gergo. The inclusion of calculation features in the FLAP core should be considered. As a temporary solution, these can be part of the NWT data object.
4. Downsampling will not be implemented in the first round. Will look into the standard solutions by scipy later.
5. Commented https://github.com/fusion-flap/nti-wavelet-tools/commit/c86146c18edafbd6360f5461f7e64ee08a9a552b
6. Quick plot (by Peti) reviewed, looks fancy.

# 2020.08.21.
1. Different calculated parameters from raw signal should be a `datablock` property (sampling frequency, signal length), GUI should get it from there.
2. Gergo organizes meeting with FLAP folks - September 4 preferably.
3. Quick plot looks awesome.
4. Detailed plotting might need to save "userprofile" for custom settings.
5. `datablock` could be loaded and saved to both .h5 and .flap extensions, should be clarified how.
6. Marci implements `datablock` in the core, GUI creates and empty object of it, and load/raw/signal loads data into this structure. (load and save should be a function of the `datablock`).

# 2020.08.28.
A. Reviewed current status of the core module.

 1. Peti tested: readsav is to be imported directly from scipy.io, some problem with use of convert_dict_to_flap (maybe with unflattened IDL sav file)
 2. IDL processed sav files can be handled with Python. Peti commented some useful commands to https://github.com/fusion-flap/nti-wavelet-tools/issues/19. Based on this, it was decided to retry implementing the reading of IDL sav files as produced by released versions of the NTI Wavelet Tools.
 3. reset of variables should be added before loading (inside try-except)
 4. Pickle save needs to be sorted.
 5. Load switch routine to be added, which switches between load routines based on the extension. 

B. NTI in NTI Wavelet Tools needs to be figured out, logo designed, and custom save file extension decided.

C. GUI Plotting reviewed

 6. Mode numbers are to be plotted on the hue colour scale with maximum intensity.
 7. Marci will write a few useful data access commands to https://github.com/fusion-flap/nti-wavelet-tools/issues/18

# 2020.09.04.

1. FLAP - NTIWT meeting happened.
2. Old IDL NTI Wavelet Tools was presented by Gergo.
3. New python wavelet tools was presented by Peti.
4. FLAP could provide the backbone for the frontend of the new Python gui.
5. New routines (spectrogram, modenumber, coherence etc.) could be added to FLAP as methods&functions. But this needs the restructuring of the current FLAP object. 
6. A master object was recommended which could provide the basis of later calculations through inheritance. 
7. Interactive plot functionality - calculate phase-relative probe position graph clicking on the given time-frequency point.
8. Custom colorscale was suggested by Gabor for modenumber plotting blue1->red1->green1->blue2->... (N = 0-1-2-3-4->...) 

# 2020.09.11.

1. FLAP working session, where the end goal is to create NTIWT compatible bare FLAP class, from where we would inherit.
2. In the long term the python version will be the main branch.
3. Detailed plotting - given time-frequency point -> phase-diagram (modenumber) / at spectrogram --> polar coordinate & amplitude
4. Colorscale for modenumber plotting?
5. For next week have a 100% ready
6. Plotting in the detailed plotting window with multiplotting? (marking the position of the phase-diagram, making export a single figure easy)
7. Time axis overlayed? - correct it
8. Covert byte_to_string to be remove

# 2020.09.21.

1. Text on the quick plot is nice. It is ok that it is moveable. Just let it have a white background so that it is visible if someone decides to have it on the plot.
2. All placeholders are to be filled in with some sensible text.
3. Marci will finish the reading till Wednesday.
4. Custom mode number colour scale looks fantastic!
5. Time axis is still too crowded. Peti needs help in fixing.
6. Calling of new GUI with data was discussed. `Core` could be filled and used to initialize the GUI.
7. Unused functionality should be hidden. Commented or otherwise.
8. Merge to development next week.
9. Everyone should test the GUI.

# 2020.09.28.

1. Data object can handle wavelet transforms, but importing all relevant data should be checked (Marci).
2. Long-term issues will not necessarily be closed but can be moved to next release.
3. After the merge of the python-new-GUI branch, in the course of the further development, issue-specific branches will be created to facilitate parallel development. Pull requests to development will be reviewed.
4. Name has been discussed. New logo to be revisited. https://github.com/fusion-flap/nti-wavelet-tools/issues/31
5. Peti will sort out the coordinate ambiguity. https://github.com/fusion-flap/nti-wavelet-tools/issues/18
6. Menu discussed. Limited functionality to be implemented. https://github.com/fusion-flap/nti-wavelet-tools/issues/4
7. Gergo will do IDL-Python integration on Thursday. https://github.com/fusion-flap/nti-wavelet-tools/issues/30

# 2020.10.05.
1. Installation guide should be formulated. It should be going into the README.md. Marci will implement it.
2. User's guide would be nice.
3. Spectrogram -> energy density (plus update colorscale).
4. Reset should reset plot window as well.
5. Partial calculations should be supported. (like spectrogram done and we only want to reset modenumber calculation)
6. Plotting, low frequency (DC) can distort colorscale, it might be beneficial to ignore low frequency DC, and recolor just "interesting part".
7. Short wait might be nice after loading data. (to have time to print into logging)

# 2020.10.12.
1. User-experience branch testing is ongoing - further developments can be seen at its issue [33](https://github.com/fusion-flap/nti-wavelet-tools/issues/33).
2. Gabor tests the new python gui based on instructions given in README.md
3. Resized logo needed for it - Gergo will do it.
4. Wiki is getting expanded, further ideas for it can be found at [git-community](https://github.com/fusion-flap/nti-wavelet-tools/community).

# 2020.11.09.
- Higher priority development steps have been discussed:
1. Check if the FLAP environment is ready or not for implementing time-frequency analysis there.
2. Separated plotting window for detailed plotting - (clicked point + amplitude/phase diagram). Start to create rough surface
- Any feature devel MUST have a new branch! 

# 2020.12.01.
1. Discussion about testing of the NTIWT.
2. GUI testing might be possible through the logger
3. Minor modifications could still go to user-experience
4. Readme.md was updated by Gergo
5. Laci should be consulted

# 2020.12.14.
1. Discussed main features to be developed: calculation back-end, mode number GUI, ridge following GUI
2. After release 2.0.0 we will discuss with Geri about a possible IPP contribution to the ridge following GUI
3. TFTR mode number paper to Geri
4. Now installing NWT and FLAP to beam --> input to documentation
5. We see no obstacle of deploying at ASDEX

# 2021.01.26.
1. References for NTI WT should be collected --> see issue #42
2. IDL-Pyhton GUI path in development --> see issue  #30