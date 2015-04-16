The following sections detail the use cases software requirements specifications for the ViewRay Field Uniformity-Timing Check tool.  Each use case is assigned a letter ID and describes the rationale, intended users, preconditions, a step by step sequence of events, and the software tool version where this use case was introduced.  

Software requirements are classified into three categories: user interface, functional, and non-functional.  Non-functional requirements are further broken down into three additional types: performance, compatibility and documentation.  Each interface and functional requirement is traced to a specific use case and step within the course of events and is provided a four character ID, where the first character is a letter indicating the requirement type and the final three are an incremental number.

Performance requirements may reference _modern hardware_.  This refers to a typical base-level configuration of a business desktop or laptop computer, which would include a 64-bit operating system, 4 GB of RAM, and Intel Core i5 processor at minimum.  Refer to the [[Unit Testing]] page for details on the system configuration used to verify these requirements.

To determine which requirements apply to a given software version, trace the requirement back to the Use Case using the referenced Use Case letter ID and note the version.  It is implied that all specifications attached to Use Cases that include the statement _and forward_ will continue to be applied to the current and all future versions of the application.

## Contents

* [Use Cases](#use-cases)
* [User Interface Requirements](#user-interface-requirements)
* [Functional Requirements](#functional-requirements)
* [Performance Requirements](#performance-requirements)
* [Compatibility Requirements](#compatibility-requirements)
* [Documentation Requirements](#documentation-requirements)

## Use Cases

| ID | A |
|----|---|
| Summary | Load a patient archive and export DICOM CT, Structures, and Dose |
| Rationale | This is the first primary use case for this application, where the user is looking to extract DICOM files for a plan delivered to a patient from a TomoTherapy patient archive. |
| Users | Medical physicist, dosimetrist |
| Preconditions | The user has a patient archive containing an approved plan |
| Course of Events | <ol><li>The user installs the TomoExport application<li>The user executes the application from MATLAB<li>The user selects the location of the archive<li>The application loads the first approved plan<li>The user exports the DICOM files to a specified folder<li>The user selects a different plan</ol> |
| Version | 1.0.0 and forward |

## User Interface Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| U001 | A | 3 | A graphical user interface shall open when the user executes TomoExport |
| U002 | A | 4 | The interface shall include a button to __Browse__ for the patient archive |
| U003 | A | 4 | Upon clicking the __Browse__ button, the user shall be prompted with a file selection dialog box |
| U004 | A | 5 | Upon selecting input data, the first approved plan in the patient archive shall automatically be loaded |
| U005 | A | 5 | The interface shall list name and path of the selected file |
| U006 | A | 5 | The user shall see a progress bar while the data is loaded |
| U007 | B | 3 | The interface shall include a plot which displays the CT, structures, and dose |
| U008 | C | 3 | The interface shall include a table which lists patient information |
| U009 | E | 1 | The interface shall include a __DICOM Export__ button |
| U010 | A | 4 | Upon clicking the __DICOM Export__ button, the user shall be prompted with a directory selection dialog box |
| U011 | A | 5 | The user shall see a progress bar while the DICOM files are exported |

## Functional Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| F001 | A | 3 | If not all components of the application are present, the application shall throw an error to the user |


## Performance Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| P001 | A | 3 | The application shall load in less than 2 seconds on modern hardware |
| P002 | A | 5 | The application shall load a patient archive in less than 30 seconds on modern hardware |
| P003 | A | 2 | The application shall generate DICOM files in less than 90 seconds on modern hardware |

## Compatibility Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| C001 | A | 3 | The application shall run successfully on 64-bit Windows 7 |
| C002 | A | 3 | The application shall run successfully on Windows 8 |
| C003 | A | 3 | The application shall run successfully on the latest version of Mac OSX |
| C004 | A | 3 | The application shall run successfully on Ubuntu 12 |
| C005 | A | 3 | The application shall run successfully on Ubuntu 14 |
| C006 | A | 3 | The application shall run successfully using MATLAB R2012a |
| C007 | A | 3 | The application shall run successfully using MATLAB R2012b |
| C008 | A | 3 | The application shall run successfully using MATLAB R2013a |
| C009 | A | 3 | The application shall run successfully using MATLAB R2013b |
| C010 | A | 3 | The application shall run successfully using MATLAB R2014a |
| C011 | A | 3 | The application shall run successfully using MATLAB R2014b |
| C012 | A | 5 | The application shall be capable of loading DatabaseVersion 2 patient archives |
| C013 | A | 5 | The application shall be capable of loading DatabaseVersion 6 patient archives |
| C014 | A | 5 | The application shall be capable of loading CoordinatedPlan patient archives |
| C015 | A | 5 | The application shall be capable of loading EnhancedReportsFinal patient archives |
| C016 | A | 5 | The application shall be capable of loading TPPlus1 patient archives |

## Documentation Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| D001 | A | 1 | Documentation shall be provided to describe how to install and run the application |