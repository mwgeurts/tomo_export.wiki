The following sections describe the file formats, MATLAB releases and toolboxes, and Operating Systems validated with this application. Software compatibility is tested by executing the automated unit test harness in each MATLAB release on each Operating System.  The unit test results from the primary test platform are documented on the [[Unit Testing]] page.

## Contents

* [Patient Archives](patient-archives)
* [MATLAB Toolboxes](matlab-toolboxes)
* [Operating Systems and MATLAB Releases](operating-systems-and-matlab-releases)

## Patient Archives

| Database Version | v.1.0 | v1.0.5 | v1.1.0 | v1.2.0 | v1.2.2 | v1.3.0
|------------------|-------|--------|--------|--------|--------|--------|
| 2 | Not Supported | Validated | Validated | Validated | Validated | |
| 6 | Not Supported | Validated | Validated | Validated | Validated | |
| CoordinatedPlan | Validated | Validated | Validated | Validated | Validated | |
| EnhancedReportsFinal | Validated | Validated | Validated | Validated | Validated | |
| TPPlus1 | Validated | Validated | Validated | Validated | Validated | Validated |

## MATLAB Toolboxes

| Toolbox | Required | Function |
|---------|----------|----------|
| Image Processing | Required | `dicomwrite()` function used for writing DICOM reference data |
| Parallel Computing | Optional | `gpuDevice()`, `gpuArray()`, and `interp3()` used during plan load |

## Operating Systems and MATLAB Releases

| MATLAB | OSX 10.12 | OSX 10.10 | Windows 11 | Windows 8 | Windows 7 | Ubuntu 14 | Ubuntu 12 |
|--------|-----------|-----------|------------|-----------|-----------|-----------|-----------|
| R2026a |  |  | Validated  |  |  |  |
| R2017a | Validated |  |  |  | Validated |  |  |
| R2016b | Validated |  |  |  |  |  |  |
| R2015a |  | Validated |  |  |  |  |  |
| R2014b |  | Validated |  |  |  |  |  |