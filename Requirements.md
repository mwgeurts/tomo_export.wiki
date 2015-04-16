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
| Course of Events | <ol><li>The user installs the TomoExport application<li>The user executes the application from MATLAB<li>The user selects the location of the archive<li>The application loads the first approved plan<li>The user verifies that this is the desired plan to be exported<li>The user exports the DICOM files to a specified folder<li>The user selects a different approved plan and repeats the export</ol> |
| Version | 1.0.0 and forward |

## User Interface Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| U001 | A | 2 | A graphical user interface shall open when the user executes TomoExport |
| U002 | A | 3 | The interface shall include a button to __Browse__ for the patient archive |
| U003 | A | 3 | Upon clicking the __Browse__ button, the user shall be prompted with a file selection dialog box |
| U004 | A | 4 | Upon selecting a patient archive, the first approved plan in the patient archive shall automatically be displayed |
| U005 | A | 4 | The interface shall list name and path of the selected file |
| U006 | A | 4 | The user shall see a progress bar while the data is loaded |
| U007 | B | 5 | The interface shall include a plot which displays the CT, structures, and dose |
| U008 | C | 5 | The interface shall include a table which lists patient information |
| U009 | E | 6 | The interface shall include a __DICOM Export__ button |
| U010 | A | 6 | Upon clicking the __DICOM Export__ button, the user shall be prompted with a directory selection dialog box |
| U011 | A | 5 | The user shall see a progress bar while the DICOM files are exported |
| U012 | A | 7 | The interface shall contain a dropdown menu containing all approved plans |

## Functional Requirements

| ID | Case | Step | Requirement |
|----|------|------|-------------|
| F001 | A | 2 | If not all components of the application are present, the application shall throw an error to the user |
| F002 | A | 3 | If the user does not select a file, the application will resume without error |
| F003 | A | 3 | If the user provides an invalid file, he/she shall be notified |
| F004 | A | 4 | The application shall find all approved plans within the provided patient archive |
| F005 | A | 7 | The application shall list the UID of all plans within the plan selection dropdown menu |
| F005 | A | 4 | The application shall automatically load the first plan |
| F006 | A | 7 | When the user selects a different plan, the new plan will be loaded |
| F007 | A | 5 | The application shall parse and display the CT, structures, and dose for the selected plan |
| F008 | A | 5 | The structures shall be displayed as line polygons in the color specified by the plan |
| F009 | A | 5 | The CT shall be displayed with appropriate contrast to view relevant anatomy |
| F010 | A | 5 | The dose shall be displayed as a transparent color wash over the CT |
| F011 | A | 5 | The viewer shall be capable of viewing Transverse, Coronal, or Sagittal planes |
| F012 | A | 5 | The user shall be able to adjust the dose transparency |
| F013 | A | 5 | The user shall be able to adjust the plane |
| F014 | A | 5 | The dose scale shall be displayed next to the image |
| F015 | A | 5 | The patient name, plan name, and general plan information shall be displayed in a table for the selected plan |
| F016 | A | 6 | After loading a plan the __DICOM Export__ button shall be enabled |
| F017 | A | 6 | After pressing __DICOM Export__ ,if the user does not select a directory the resume without error |
| F018 | A | 6 | The application shall create CT, RTStruct, and Dose subfolders within the selected export directory |
| F019 | A | 6 | The application shall export the CT image in DICOM format for the selected plan to the CT subdirectory |
| F020 | A | 6 | The application shall export the structure set in DICOM RTSS format for the selected plan to the RTStruct subdirectory |
| F021 | A | 6 | The application shall export the Dose volume in DICOM format for the selected plan to the Dose subdirectory |
| F022 | A | 6 | The DICOM CT shall be capable of being imported into MIM without error |
| F023 | A | 6 | The DICOM RTStruct shall be capable of being imported into MIM without error |
| F024 | A | 6 | The DICOM Dose shall be capable of being imported into MIM without error |
| F025 | A | 6 | The DICOM RTStruct shall be linked to the CT via appropriate UID references |
| F026 | A | 6 | The DICOM Dose shall be linked to the CT via appropriate UID references |
| F027 | A | 6 | When registered in MIM to the DICOM CT, RTStruct, and Dose files exported from the TomoTherapy planning station for the same patient and plan, the datasets will appear identical to files exported from this application |
| F028 | A | 6 | The DVHs generated in MIM from the files exported from this application will be identical to the DVHs generated from the TomoTherapy planning station datasets |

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
| D001 | A | 1 | Documentation shall be provided to describe how to install the application |
| D002 | A | 2 | Documentation shall be provided to describe how to run the application |