# Difference Imaging examples from the LSST Software Stack

The frames are from the Virgo_survey_T28 field for UT2.

Science Frame (17/04/2018):

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/calexp_science_VST28.png)

Reference Frame (15/04/2018):

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/calexp_reference_VST28.png)

Our first output is:

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/diffexp_noPC.png)

The second output is the same difference exposure but now we convolve science image by its PSF before PSF-matching:

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/diffexp_PC.png)

When we are using the doPreConvolve, the detections catalogue seems to be more accurate.

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/detections_noPC_vs_PC.png)

An example of the matched exposure (astrometrically aligned and PSF-matched template exposure) created by the LSST stack software without and with doPreConvolve:

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/matchexp_noPC_vs_PC.png)

### Extended Objects

In many cases, stack seems to do a good job and removes the object completely:

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/galaxy1.png)

There are other cases, however, where we get residuals. That depends on the brightness but also if the galaxy is at the good PSF region or not.

![](https://github.com/GOTO-OBS/obs_goto/wiki/Images/galaxy2.png)