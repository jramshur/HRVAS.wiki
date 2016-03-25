# Installation

Below are instructions for the two installation types available for HRVAS. Type 1 describes how to install HRVAS for use without MATLAB. Type 2 describes how to install/setup HRVAS if you have MATLAB installed. If you don’t know what MATLAB is…then Type 1 is for you.

## Type 1: Standalone Application

**Software Dependencies:** Software needed to run HRVAS 

- MATLAB Compiler Runtime (MCR) vxx or higher -OR- MATLAB v20xx or higher

*[Note] Older versions probably work as long as it’s not too old. If you have MATLAB installed you likely already have the MCR installed.*

### How to Install
1. Download the MCRInstaller.exe and HRVAS_v1.0.1.zip files from Sourceforge site: [https://sourceforge.net/projects/hrvas/files/Standalone Application/](https://sourceforge.net/projects/hrvas/files/Standalone%20Application/)
2. Install the MATLAB Compiler Runtime (MCR). Download and run MCRInstaller.exe. MCR is needed to allow HRVAS to run outside of the MATLAB environment.
3. Unzip the HRVAS_v1.0.1.zip package. Run HRVAS.exe to open the user interface.


## Type 2: Using MATLAB

### MATLAB Dependencies:

Below are a list of dependencies that must be present and/or installed before using HRVAS in MATLAB.

**Software Dependencies:** Software needed to run HRVAS 

- MATLAB v2008 or higher - Older versions probably work as long as it’s not too old. If you don’t have MATLAB, please use the stand-alone version.

**MATLAB Toolbox Dependencies:** Toolboxes needed to run certain aspects of HRVAS

- MATLAB Signal Processing Toolbox (needed for frequency analysis)
- MATLAB Wavelet Toolbox (OPTIONAL, needed IF using wavelet filtering)
- Curve fitting Toolbox (only needed if using the "smooth" function for detrending)

**File Dependencies:** other files needed to run HRVAS

- HRVAS.m - primary GUI for HRVAS
- timeFreqHRV.m – time-frequency HRV function
- poincareHRV.m – Poincare HRV function
- timeDomainHRV.m – time-domain HRV function
- freqDomainHRV.m – freq-domain HRV function
- nonlinearHRV.m – nonlinear HRV function
- locateOutliers.m - locates IBI outliers or ectopic beats
- batchHRV.m – batch processing function
- exportHRV.m – function to export HRV
- ellipsedraw.m – draws ellipse for Poincare plots (by another author)
- lomb2.m – computes Lomb-Scargle PSD
- preProcessIBI.m – function to preprocess IBI
- replaceOutliers.m – function that replaces IBI outliers
- slidingWindow.m – function to get increments for sliding window
- wavelet.m – wavelet functions (by another author)

### How to Install
1. Download or clone the HRVAS GitHub repository found here: [https://github.com/jramshur/HRVAS](https://github.com/jramshur/HRVAS)
2.  Run the *main.m* file within MATLAB to open the user interface.

### Page Todo
- update the standalone install section