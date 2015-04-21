The following tables list header tags specified by the CT, RT Structure Set, RT Plan, and RT Dose Image DICOM files exported by this tool.  If the value is plan-specific, a brief description of how the value is derived is included.

Note, new unique identifiers are created for all SOP Instance UIDs, the Frame Of Reference UID, and Study/Series UIDs.  Thus, two exports of the same patient will result in DICOM files that are identical in application but unique in identification by the DICOM storage server.  Unique DICOM UIDs are computed using the MATLAB `dicomuid()` function.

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
| 0008,0016 | [UI] SOP Class UID | 1.2.840.10008.5.1.4.1.1.2  |
| 0008,0018 | [UI] SOP Instance UID | same unique UID as above |
| 0008,0022 | [DA] Acquisition Date | date plan was approved |
| 0008,0032 | [TM] Acquisition Time | time plan was approved |
| 0008,0060 | [CS] Modality | CT |
| 0008,0070 | [LO] Manufacturer | MATLAB `version` |
| 0008,1030 | [LO] Study Description | plan label from archive |
| 0008,103E | [LO] Series Description | TomoTherapy Plan |
| 0008,1090 | [LO] Manufacturer Model Name | WriteDICOMImage |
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
| 0002,0001 | [OB] File Meta Information Version | 00\01 |
| 0002,0002 | [UI] Media Storage SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.3 |
| 0002,0003 | [UI] Media Storage SOP Instance UID | unique UID determined via `dicomuid` |
| 0002,0010 | [UI] Transfer Syntax UID | 1.2.840.10008.1.2 |
| 0002,0012 | [UI] Implementation Class UID | 1.3.6.1.4.1.9590.100.1.3.100.7.1 |
| 0002,0013 | [SH] Implementation Version Name | MATLAB IPT 7.1 |
| 0008,0005 | [CS] Specific Character Set | ISO_IR 100 |
| 0008,0012 | [DA] Instance Creation Date | date plan was approved |
| 0008,0013 | [TM] Instance Creation Time | time plan was approved |
| 0008,0016 | [UI] SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.3 |
| 0008,0018 | [UI] SOP Instance UID | same unique UID as above |
| 0008,0060 | [CS] Modality | RTSTRUCT |
| 0008,0070 | [LO] Manufacturer | MATLAB `version` |
| 0008,1030 | [LO] Study Description | plan label from archive |
| 0008,103E | [LO] Series Description | TomoTherapy Plan |
| 0008,1090 | [LO] Manufacturer Model Name | WriteDICOMStructures |
| 0010,0010 | [PN] Patient Name | name from patient archive |
| 0010,0020 | [LO] Patient ID | ID from patient archive |
| 0010,0030 | [DA] Patient Birth Date | birth date from patient archive |
| 0010,0040 | [CS] Patient Sex | sex from patient archive |
| 0010,1010 | [AS] Patient Age |  |
| 0018,1020 | [LO] Software Version | 1.1 | 
| 0020,000D | [UI] Study Instance UID | [study instance UID from CT](#dicom-ct-image) |
| 0020,000E | [UI] Series Instance UID | unique UID determined via `dicomuid` |
| 0028,0002 | [US] Samples per Pixel | 1 |
| 0028,0004 | [CS] Photometric Interpretation | MONOCHROME2 |
| 0028,0010 | [US] Rows | 0 |
| 0028,0011 | [US] Columns | 0 |
| 0028,0100 | [US] Bits Allocated | 16 |
| 0028,0101 | [US] Bits Stored | 16 |
| 0028,0102 | [US] High Bit | 15 |
| 0028,0103 | [US] Pixel Representation | 0 |
| 0028,0106 | [US] Smallest Image Pixel Value |  |
| 0028,0107 | [US] Largest Image Pixel Value |  |
| 3006,0002 | [SH] Structure Set Label |  |
| 3006,0008 | [DA] Structure Set Date | date plan was approved |
| 3006,0009 | [TM] Structure Set Time | time plan was approved |
| 3006,0010 | [SQ] Referenced Frame of Reference Sequence | [see table below](#referenced-frame-of-reference-sequence) |
| 3006,0020 | [SQ] Structure Set ROI Sequence | [see table below](#structure-set-roi-sequence) |
| 3006,0039 | [SQ] ROI Contour Sequence | [see table below](#roi-contour-sequence) |
| 3006,0080 | [SQ] RTROI Observations Sequence | [see table below](#rtroi-observations-sequence) |
| 7FE0,0010 | [OW] Pixel Data |  |

### Referenced Frame of Reference Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0020,0052 | [UI] Frame of Reference UID | [FOR UID from CT](#dicom-ct-image) |
| 3006,0012 | [SQ] RT Referenced Study Sequence | [see table below](#rt-referenced-study-sequence) |

#### RT Referenced Study Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0009,1150 | [UI] Referenced SOP Class UID | 1.2.840.10008.3.1.2.3.1 |
| 0008,1155 | [UI] Referenced SOP Instance UID | [study instance UID from CT](#dicom-ct-image) |
| 3006,0014 | [SQ] RT Referenced Series Sequence | [see table below](#rt-referenced-series-sequence) |

##### RT Referenced Series Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0020,000E | [UI] Series Instance UID | [series instance UID from CT](#dicom-ct-image) |
| 3006,0016 | [SQ] Contour Image Sequence | [see table below](#contour-image-sequence) |

##### Contour Image Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0008,1155 | [UI] Referenced SOP Instance UID | [SOP instance UIDs from CT](#dicom-ct-image)

### Structure Set ROI Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 3006,0022 | [IS] ROI Number | structure number (1,2,3...) |
| 3006,0024 | [UI] Referenced Frame Of Reference UID | [FOR UID from CT](#dicom-ct-image) |
| 3006,0026 | [LO] ROI Name | structure name |

### ROI Contour Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 3006,002A | [IS] ROI Display Color | structure color in RGB |
| 3006,0040 | [SQ] Contour Sequence | [see table below](#contour-sequence) |
| 3006,0084 | [IS] Referenced ROI Number | structure number (1,2,3...) |

#### Contour Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 3006,0042 | [CS] Contour Geometric Type | CLOSED_PLANAR |
| 3006,0045 | [DS] Contour Offset Vector | 0\0\0 |
| 3006,0046 | [IS] Number of Contour Points | number of points for this contour |
| 3006,0050 | [DS] Contour Data | vector of contour point coordinates |

### RTROI Observations Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 3006,0082 | [IS] Observation Number | structure number (1,2,3...) |
| 3006,0084 | [IS] Referenced ROI Number | structure number (1,2,3...) |
| 3006,00A4 | [CS] RTROI Interpreted Type | ORGAN |

## DICOM RT Plan

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0002,0001 | [OB] File Meta Information Version | 00\01 |
| 0002,0002 | [UI] Media Storage SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.5 |
| 0002,0003 | [UI] Media Storage SOP Instance UID | unique UID determined via `dicomuid` |
| 0002,0010 | [UI] Transfer Syntax UID | 1.2.840.10008.1.2 |
| 0002,0012 | [UI] Implementation Class UID | 1.3.6.1.4.1.9590.100.1.3.100.7.1 |
| 0002,0013 | [SH] Implementation Version Name | MATLAB IPT 7.1 |
| 0008,0005 | [CS] Specific Character Set | ISO_IR 100 |
| 0008,0012 | [DA] Instance Creation Date | date plan was approved |
| 0008,0013 | [TM] Instance Creation Time | time plan was approved |
| 0008,0016 | [UI] SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.5 |
| 0008,0018 | [UI] SOP Instance UID | same unique UID as above |
| 0008,0020 | [DA] Study Date | date plan was approved |
| 0008,0030 | [TM] Study Time | time plan was approved |
| 0008,0060 | [CS] Modality | RTPLAN |
| 0008,0070 | [LO] Manufacturer | MATLAB `version` |
| 0008,1030 | [LO] Study Description | plan label from archive |
| 0008,103E | [LO] Series Description | TomoTherapy Plan |
| 0008,1090 | [LO] Manufacturer Model Name | WriteDICOMPlan |
| 0010,0010 | [PN] Patient Name | name from patient archive |
| 0010,0020 | [LO] Patient ID | ID from patient archive |
| 0010,0030 | [DA] Patient Birth Date | birth date from patient archive |
| 0010,0040 | [CS] Patient Sex | sex from patient archive |
| 0010,1010 | [AS] Patient Age |  |
| 0018,1020 | [LO] Software Version | 1.1 | 
| 0020,000D | [UI] Study Instance UID | [study instance UID from CT](#dicom-ct-image) |
| 0020,000E | [UI] Series Instance UID | unique UID determined via `dicomuid` |
| 0020,0052 | [UI] Frame of Reference UID | [FOR UID from CT](#dicom-ct-image) |
| 0020,1040 | [LO] Position Reference Indicator | OM |
| 0028,0002 | [US] Samples per Pixel | 1 |
| 0028,0004 | [CS] Photometric Interpretation | MONOCHROME2 |
| 0028,0010 | [US] Rows | 0 |
| 0028,0011 | [US] Columns | 0 |
| 0028,0100 | [US] Bits Allocated | 16 |
| 0028,0101 | [US] Bits Stored | 16 |
| 0028,0102 | [US] High Bit | 15 |
| 0028,0103 | [US] Pixel Representation | 0 |
| 0028,0106 | [US] Smallest Image Pixel Value |  |
| 0028,0107 | [US] Largest Image Pixel Value |  |
| 300A,0002 | [SH] RT Plan Label | plan label from archive |
| 300A,000C | [CS] RT Plan Geometry | PATIENT |
| 300A,000E | [ST] Prescription Description | ##.#% of the prescription volume receives at least ##.# Gy |
| 300A,0070 | [SQ] Fraction Group Sequence | [see table below](#fraction-group-sequence) |
| 300A,00B0 | [SQ] Beam Sequence | [see table below](#beam-sequence) |
| 300A,0180 | [SQ] Patient Setup Sequence | [see table below](#patient-setup-sequence) |
| 300C,0070 | [SQ] Referenced Structure Set Sequence | [see table below](#referenced-structure-set-sequence) |
| 300E,0002 | [CS] Approval Status | APPROVED |
| 300E,0004 | [DA] Review Date | date plan was approved |
| 300E,0005 | [TM] Review Time | time plan was approved |
| 300E,0005 | [PN] Reviewer Name | name of approving user from archive |
| 7FE0,0010 | [OW] Pixel Data |  |

### Fraction Group Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 300A,0071 | [IS] Fraction Group Number | 1 |
| 300A,0078 | [IS] Number Of Fractions Planned | number of fractions |
| 300A,0080 | [IS] Number of Beams | 1 |
| 300C,0004 | [SQ] Referenced Beam Sequence | [see table below](#referenced-beam-sequence) |
| 300C,0050 | [SQ] Referenced Dose Reference Sequence | [see table below](#referenced-dose-reference-sequence) |

#### Referenced Beam Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 300A,0086 | [DS] Beam Meterset | 1 |
| 300C,0006 | [IS] Referenced Beam Number | 1 | 

#### Referenced Dose Reference Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 300A,0026 | [DS] Target Prescription Dose | prescription dose, in Gy |

### Beam Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0008,0070 | [LO] Manufacturer | TomoTherapy Incorporated | 
| 0008,1090 | [LO] Manufacturer Model Name | Hi-Art |
| 300A,00B2 | [SH] Treatment Machine Name | serial number of treatment system for approved plan |
| 300A,00B3 | [CS] Primary Dosimeter Unit | MINUTE |
| 300A,00B4 | [DS] Source Axis Distance | 850 mm |
| 300A,00C2 | [LO] Beam Name | Helical TomoTherapy Beam or Fixed_Angle TomoTherapy Beam |
| 300A,00C6 | [CS] Radiation Type | PHOTON |
| 300A,00CE | [CS] Treatment Delivery Type | TREATMENT |
| 300A,00D0 | [IS] Number Of Wedges | 0 |
| 300A,00E0 | [IS] Number of Compensators | 0 |
| 300A,00ED | [IS] Number of Boli | 0 |
| 300A,00F0 | [IS] Number of Blocks | 0 |
| 300A,010E | [DS] Final Cumulative Meterset Weight | 1 |
| 300A,0110 | [IS] Number of Control Points | number of sinogram projections |
| 300A,0111 | [SQ] Control Point Sequence | [see table below](#control-point-sequence) |
| 300C,006A | [IS] Referenced Patient Setup Number | 1 |

#### Control Point Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 300A,0112 | [IS] Control Point Index | projection number (0,1,2...) |
| 300A,0114 | [DS] Nominal Beam Energy | 6 |
| 300A,011A | [SQ] Beam Limiting Device Sequence | [see table below](#beam-limiting-device-sequence) |
| 300A,011E | [DS] Gantry Angle | gantry angle for projection |
| 300A,011F | [CS] Gantry Rotation Direction | CW |
| 300A,0120 | [DS] Beam Limiting Device Angle | 0 |
| 300A,0121 | [CS] Beam Limiting Device Rotation Direction | NONE |
| 300A,0122 | [DS] Patient Support Angle | 0 |
| 300A,0123 | [CS] Patient Support Rotation Direction | NONE |
| 300A,0125 | [DS] Table Top Eccentric Angle | 0 |
| 300A,0126 | [CS] Table Top Eccentric Rotation Direction | NONE |
| 300A,0128 | [DS] Table Top Vertical Position |  |
| 300A,0129 | [DS] Table Top Longitudinal Position |  |
| 300A,012A | [DS] Table Top Lateral Position |  |
| 300A,012C | [DS] Isocenter Position | isocenter coordinates for projection |
| 300A,0134 | [DS] Cumulative Meterset Weight | `(projection number + 1) / total number of projections` |

##### Beam Limiting Device Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 300A,00B8 | [CS] RT Beam Limiting Device Type | X or ASYMY |
| 300A,011C | [DS] Leaf Jaw Positions | -200\200 for X or dynamic jaw position for ASYMY, in mm |

### Patient Setup Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0018,5100 | [CS] Patient Position | orientation from patient archive |
| 300A,0182 | [IS] Patient Setup Number | 1 |
| 300A,01B0 | [CS] Setup Technique | ISOCENTRIC |

### Referenced Structure Set Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0008,1150 | [UI] Referenced SOP Class UID | 1.2.840.10008.5.1.5.1.1.481.3 |
| 0008,1155 | [UI] Referenced SOP Instance UID | [SOP instance UID from structure set](#dicom-rt-structure-set) |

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
| 0008,1090 | [LO] Manufacturer Model Name | WriteDICOMDose |
| 0010,0010 | [PN] Patient Name | name from patient archive |
| 0010,0020 | [LO] Patient ID | ID from patient archive |
| 0010,0030 | [DA] Patient Birth Date | birth date from patient archive |
| 0010,0040 | [CS] Patient Sex | sex from patient archive |
| 0010,1010 | [AS] Patient Age |  |
| 0018,0050 | [DS] Slice Thickness | IEC-Y thickness, in mm |
| 0018,1020 | [LO] Software Version | 1.1 | 
| 0020,000D | [UI] Study Instance UID | [study UID from CT](#dicom-ct-image) |
| 0020,000E | [UI] Series Instance UID | unique UID determined via `dicomuid` |
| 0020,0032 | [DS] Image Position Patient | start coordinates, in mm |
| 0020,0052 | [UI] Frame of Reference UID | [FOR UID from CT](#dicom-ct-image) |
| 0020,1002 | [IS] Images in Acquisition | 1 |
| 0020,1041 | [DS] Slice Location | IEC-Y of first slice, in mm |
| 0028,0002 | [US] Samples Per Pixel | 1 |
| 0028,0004 | [CS] Photometric Interpretation | MONOCHROME2 |
| 0028,0008 | [IS] Number of Frames | number of IEC-Y voxels |
| 0028,0010 | [US] Rows | number of IEC-Z voxels |
| 0028,0011 | [US] Columns | number of IEC-X voxels |
| 0028,0030 | [DS] Pixel Spacing | X/Z thickness, in mm |
| 0028,0100 | [US] Bits Allocated | 16 |
| 0028,0101 | [US] Bits Stored | 16 |
| 0028,0102 | [US] High Bit | 15 |
| 0028,0103 | [US] Pixel Representation | 0 |
| 0028,0106 | [US] Smallest Image Pixel Value | `min(image)` |
| 0028,0107 | [US] Largest Image Pixel Value | 65535 |
| 3004,0002 | [CS] Dose Units | Gy |
| 3004,0004 | [CS] Dose Type | PHYSICAL |
| 3004,000C | [DS] Grid Frame Offset Vector | IEC-Y values relative to first slice, in mm |
| 3004,000E | [DS] Dose Grid Scaling | Conversion of image value (uint16) to dose (Gy) |
| 3004,0014 | [CS] Tissue Heterogeneity Correction | ROI_OVERRIDE |
| 300C,0002 | [SQ] Referenced RT Plan Sequence | [see table below](#referenced-rt-plan-sequence) |
| 300C,0060 | [SQ] Referenced Structure Set Sequence | [see table below](#referenced-structure-set-sequence-1) |
| 7FE0,0010 | [OW] Pixel Data | 3D dose data, converted to uint16 |

### Referenced RT Plan Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0008,1150 | [UI] Referenced SOP Class UID | 1.2.840.10008.5.1.4.1.1.481.5 |
| 0008,1155 | [UI] Referenced SOP Instance UID | [SOP instance UID from RT Plan](#dicom-rt-plan) |

### Referenced Structure Set Sequence

| Tag ID | Tag Name | Value |
|--------|----------|-------|
| 0008,1150 | [UI] Referenced SOP Class UID | 1.2.840.10008.5.1.5.1.1.481.3 |
| 0008,1155 | [UI] Referenced SOP Instance UID | [SOP instance UID from structure set](#dicom-rt-structure-set) |