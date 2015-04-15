The following sections describe the file formats, MATLAB releases and toolboxes, and Operating Systems validated with this application. Software compatibility is tested by executing the automated unit test harness in each MATLAB release on each Operating System.  The unit test results from the primary test platform are documented on the [[Unit Testing]] page.

## Contents

* [Patient Archives](patient-archives)
* [MATLAB Toolboxes](matlab-toolboxes)
* [Operating Systems and MATLAB Releases](operating-systems-and-matlab-releases)

## Patient Archives

| Database Version | v.1.0 | v1.0.1 |
|----------------|-------|--------|
| 2 | Not Supported | Validated |
| 6 | Not Supported | Validated |
| CoordinatedPlan | Validated | Validated |
| EnhancedReportsFinal | Validated | Validated |
| TPPlus1 | Validated | Validated |

## MATLAB Toolboxes

| Toolbox | Required | Function |
|---------|----------|----------|
| Image Processing | Required | `dicomwrite()` function used for writing DICOM reference data |
| Parallel Computing | Optional | `gpuDevice()`, `gpuArray()`, and `interp3()` used during plan load |

## Operating Systems and MATLAB Releases

| MATLAB | OSX 10.10 | Windows 8 | Windows 7 | Ubuntu 14 | Ubuntu 12 |
|--------|-----------|-----------|-----------|-----------|-----------|
| R2015a | Validated |  |  |  |  |
| R2014b | Validated |  |  |  |  |
| R2014a |  |  |  |  |  |
| R2013b |  |  |  |  |  |
| R2013a |  |  |  |  |  |
| R2012b |  |  |  |  |  |
| R2012a |  |  |  |  |  |