The following sections provide instructions on installing, configuring, and running the TomoTherapy Patient Archive DICOM Export Tool.

## Contents

* [Installation](#installation)
* [Compatibility](#compatibility)
* [Global Variables](#global-variables)
* [Application Use](#application-use)

## Installation

To install the most recent release of this application using MATLAB apps, download [TomoTherapy Patient Archive DICOM Export.mlappinstall](https://github.com/mwgeurts/tomo_export/archive/master.zip) from this repository, then open MATLAB, select the __Apps__ tab, and click __Install App__.  In the Install App dialog box, browse to the downloaded file and then click __Open__.  Finally, in the App Installer dialog box click __Install__ or __Reinstall__.  If using git, execute the following command.

```
git clone --recursive https://github.com/mwgeurts/tomo_export
```

## Compatibility

Refer to the [[Software Compatibility]] wiki page for more information on Operating System and MATLAB version compatibility.

## Global Variables

Global configuration variables such as default path and initial image viewer settings can be modified by changing the values in `TomoExport_OpeningFcn()` prior to execution.  Each global variable is stored in the `handles` guidata structure.  A full list of variables is provided in the following table.

| Global&nbsp;Variable | Default&nbsp;Value | Description |
|-----------------|---------------|-------------|
| descriptionPrefix | TomoTherapy&nbsp;Plan:  | Prefix for study description tag in written DICOM files. This prefix will be appended with the plan name. |
| path | `userpath()` | The initial path to search when browsing for input files.  This path will automatically be set to the location of the most recent loaded file during application execution. |
| tcsview | T | Default image orientation to display. Can be set to T (Transverse), C (Coronal), or S (Sagittal) |
| alpha | 40% | Default dose transparency. |
| unit | 0 | Unit test flag. This will be set to 1 if the application is being run as part of unit testing (see `UnitTestHarness` for more information) |

## Application Use

To launch the TomoTherapy Patient Archive DICOM Export Tool, open MATLAB and select the tool from the Apps menu or navigate to the installed directory and execute `TomoExport`.  The tool will launch a graphical user interface as shown below:

![](https://github.com/mwgeurts/tomo_export/blob/master/gui.png)

Next, click __Browse__ next to _Select Patient Archive_.  A file selection window will appear.  Navigate to the patient XML file within the archive you wish to load (appended by _patient.xml) and click __Open__.  The tool will parse the archive XML file, searching for all approved plans.  The plan UID of each identified approved plan will be added to the dropdown menu next to _Select Plan UID_, and the first plan will automatically be selected.  

Whenever the _Select Plan UID_ dropdown menu is changed, the tool will load the plan information, CT, structures, and dose for the selected plan.  The image viewer will display the plan and summary information will be displayed in the table.  

After a plan is loaded, it may be exported to DICOM by clicking __Export DICOM__.  A directory selection window will appear; navigate to the directory you wish to save to and click __Open__.  The tool will create a folder in this directory with the patient name, a subdirectory for the plan name, and subdirectories within the plan named _CT_, _Dose_, and _RTStruct_.  The CT, Dose, and RTSS DICOM files will then be saved within these subdirectories, respectively.