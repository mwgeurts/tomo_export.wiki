The following tables list all DICOM header tags specified by the various DICOM files exported by this tool and the contents of the file.

Note, new unique identifiers are created for the...

## Contents

* [DICOM CT Image](#dicom-ct-image)
* [DICOM RT Structure Set](#dicom-rt-structure-set)
* [DICOM RT Plan](#dicom-rt-plan)
* [DICOM RT Dose Image](#dicom-rt-dose-image)

## DICOM CT Image

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0002,0001 | [OB] File Meta Information Version | 00\01 |
| 0002,0002 | [UI] Media Storage SOP Class UID | 1.2.840.10008.5.1.4.1.1.2 |
| 0002,0003 | [UI] Media Storage SOP Instance UID | unique UID determined via `dicomuid` |
| 0002,0010 | [UI] Transfer Syntax UID | 1.2.840.10008.1.2 |
| 0002,0012 | [UI] Implementation Class UID | 1.3.6.1.4.1.9590.100.1.3.100.7.1 |
| 0002,0013 | [SH] Implementation Version Name | MATLAB IPT 7.1 |
| 0008,0005 | [CS] Specific Character Set | ISO_IR 100 |
| 0008,0008 | [CS] Image Type | ORIGINAL/PRIMARY/AXIAL |
| 0008,0012 | [DA] Instance Creation Date | date plan was approved |
| 0008,0013 | [TM] Instance Creation Time | time plan was approved |
| 0008,0016 | [UI] SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.2 |
| 0008,0018 | [UI] SOP Instance UID | same unique UID as above |
| 0008,0022 | [DA] Acquisition Date | date plan was approved |
| 0008,0032 | [TM] Acquisition Time | time plan was approved |
| 0008,0060 | [CS] Modality | CT |
| 0008,0070 | [LO] Manufacturer | MATLAB `version` |
| 0008,1030 | [LO] Study Description | plan label from archive |
| 0008,103E | [LO] Series Description | TomoTherapy Plan |
| 0008,1090 | [LO] Manufacturer’s Model Name | WriteDICOMImage |
| 0010,0010 | [PN] Patient Name | name from patient archive |
| 0010,0020 | [LO] Patient ID | ID from patient archive |
| 0010,0030 | [DA] Patient Birth Date | birth date from patient archive |
| 0010,0040 | [CS] Patient Sex | sex from patient archive |
| 0010,1010 | [AS] Patient Age |  |
| 0018,0050 | [DS] Slice Thickness | IEC-Y thickness, in mm |
| 0018,1020 | [LO] Software Version | 1.1 | 
| 0018,5100 | [CS] Patient Position | orientation from patient archive |
| 0020,000D | [UI] Study Instance UID | unique UID determined via `dicomuid` |
| 0020,000E | [UI] Series Instance UID | unique UID determined via `dicomuid` |
| 0020,0032 | [DS] Image Position Patient | start coordinates, in mm |
| 0020,0037 | [DS] Image Orientation Patient | 1\0\0\0\1\0 |
| 0020,0052 | [UI] Frame of Reference UID | unique UID determined via `dicomuid` |
| 0020,1002 | [IS] Images in Acquisition | number of CT slices |
| 0020,1041 | [DS] Slice Location | position of current CT slice, in mm |
| 0028,0002 | [US] Samples per Pixel | 1 |
| 0028,0004 | [CS] Photometric Interpretation | MONOCHROME2 |
| 0028,0010 | [US] Rows | number of IEC-Z voxels |
| 0028,0011 | [US] Columns | number of IEC-X voxels |
| 0028,0030 | [DS] Pixel Spacing | X/Z thickness, in mm |
| 0028,0100 | [US] Bits Allocated | 16 |
| 0028,0101 | [US] Bits Stored | 16 |
| 0028,0102 | [US] High Bit | 15 |
| 0028,0103 | [US] Pixel Representation | 0 |
| 0028,0106 | [US] Smallest Image Pixel Value | `min(image)` |
| 0028,0107 | [US] Largest Image Pixel Value | `max(image)` |
| 0028,1052 | [DS] Rescale Intercept | -1024 |
| 0028,1053 | [DS] Rescale Slope | 1 |
| 7FE0,0010 | [OW] Pixel Data | 2D image data |

## DICOM RT Structure Set

| Tag ID | Tag Name | Value |
|--------|----------|-------|

## DICOM RT Plan

| Tag ID | Tag Name | Value |
|--------|----------|-------|

## DICOM RT Dose Image

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0002,0001 | [OB] File Meta Information Version | 00\01 |
| 0002,0002 | [UI] Media Storage SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.2 |
| 0002,0003 | [UI] Media Storage SOP Instance UID | unique UID determined via `dicomuid` |
| 0002,0010 | [UI] Transfer Syntax UID | 1.2.840.10008.1.2 |
| 0002,0012 | [UI] Implementation Class UID | 1.3.6.1.4.1.9590.100.1.3.100.7.1 |
| 0002,0013 | [SH] Implementation Version Name | MATLAB IPT 7.1 |
| 0008,0005 | [CS] Specific Character Set | ISO_IR 100 |
| 0008,0008 | [CS] Image Type | ORIGINAL/PRIMARY/AXIAL |
| 0008,0012 | [DA] Instance Creation Date | date plan was approved |
| 0008,0013 | [TM] Instance Creation Time | time plan was approved |
| 0008,0016 | [UI] SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.2 |
| 0008,0018 | [UI] SOP Instance UID | same unique UID as above |
| 0008,0022 | [DA] Acquisition Date | date plan was approved |
| 0008,0032 | [TM] Acquisition Time | time plan was approved |
| 0008,0060 | [CS] Modality | RTDOSE |
| 0008,0070 | [LO] Manufacturer | MATLAB `version` |
| 0008,1030 | [LO] Study Description | plan label from archive |
| 0008,103E | [LO] Series Description | TomoTherapy Plan |
| 0008,1090 | [LO] Manufacturer’s Model Name | WriteDICOMDose |
| 0010,0010 | [PN] Patient Name | name from patient archive |
| 0010,0020 | [LO] Patient ID | ID from patient archive |
| 0010,0030 | [DA] Patient Birth Date | birth date from patient archive |
| 0010,0040 | [CS] Patient Sex | sex from patient archive |
| 0010,1010 | [AS] Patient Age |  |
| 0018,0050 | [DS] Slice Thickness | IEC-Y thickness, in mm |
| 0018,1020 | [LO] Software Version | 1.1 | 
| 0018,5100 | [CS] Patient Position | orientation from patient archive |
| 0020,000D | [UI] Study Instance UID | study UID of CT |
| 0020,000E | [UI] Series Instance UID | unique UID determined via `dicomuid` |
| 0020,0032 | [DS] Image Position | start coordinates, in mm |
| 0020,0037 | [DS] Image Orientation Patient | 1\0\0\0\1\0 |

| 0008,1140 | [SQ] Referenced Image Sequence | Class and instance UIDs of CT |



| 0020,0052 | [UI] Frame of Reference UID | FOR UID from CT |
| 0020,1002 | [IS] Images in Acquisition | 1 |
| 0028,0004 | [CS] Photometric Interpretation | MONOCHROME2 |
| 0020,1041 | [DS] Slice Location | IEC-Y of first slice, in mm |
| 0028,0008 | [IS] Number of Frames | number of IEC-Y voxels |
| 3004,000C | [DS] Grid Frame Offset Vector | IEC-Y values relative to first slice, in mm |
| 0028,0010 | [US] Rows | number of IEC-Z voxels |
| 0028,0011 | [US] Columns | number of IEC-X voxels |
| 0028,0030 | [DS] Pixel Spacing | X/Z thickness, in mm |
| 0028,0100 | [US] Bits Allocated | 16 |
| 0028,0101 | [US] Bits Stored | 16 |
| 0028,0102 | [US] High Bit | 15 |
| 0028,0103 | [US] Pixel Representation | 0 |
| 3004,0002 | [CS] Dose Units | GY |
| 3004,0004 | [CS] Dose Type | PHYSICAL |
| 3004,0014 | [CS] Tissue Heterogeneity Correction | ROI_OVERRIDE |
| 3004,000E | [DS] Dose Grid Scaling | Conversion of image value (uint16) to dose (Gy) |