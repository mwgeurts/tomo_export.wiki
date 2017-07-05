The principal features of TomoExport have been tested between versions for a set of test suites to determine if regressions have been introduced which may effect the results. These results are summarized below, grouped by test suite. Note that pre-releases have not been included in this unit testing.

Unit tests developed for performance requirements are separated from functional or interface tests (even if they execute the same code) to allow the performance metric, typically time to execute, to be reported in addition to the conventional Pass/Fail test outcome. The purpose of this, along with the cyclomatic complexity and code analyzer summary unit tests are to not only test unit test passing but to also help identify poor coding practices. Performance tests that pass requirement but are significantly worse than prior versions of the application are further analyzed for refactoring opportunities to maintain code simplicity.

## Contents

* [System Configuration](#system-configuration)
* [Input Data](#input-data)
* [Test Results](#test-results)
* [Code Coverage](#code-coverage)

## Test System Configuration

Computation times are documented based on the following system configuration and reflect elapsed real time (as opposed to CPU time). Note, other hardware configurations may also be run during compatibility testing.

| Specification | Configuration |
|---------------|---------------|
| Operating System | Mac OS X 10.12.5 |
| Processor | Intel(R) Core(TM) i7-5557U CPU @ 3.10GHz |
| Frequency | 3100 MHz |
| Number of Cores | 2 |
| Memory | 15.19 GB (3.47 GB available) |
| Graphics Card | No compatible GPU device found |
| Graphics Total Memory | |
| Graphics Memory Available | |
| CUDA Version | |
| MATLAB Version | R2016b |


## Input Data

The following test cases were used during unit testing. Where applicable, each unit test was run sequentially with each case. Reference data corresponding to each test case was used to confirm that the tool output matches the expected output.

| Test Case | Location |
|------------|----------|
| DB v2 | ../test_data/DBv2/Anon_0007.xml |
| DB v6 | ../test_data/DBv6/Anon_0002_patient.xml |
| CoordinatedPlan | ../test_data/CoordinatedPlan/Anon_0001_patient.xml |
| EnhancedReportsFinal | ../test_data/EnhancedReportsFinal/Anon_0003_patient.xml |
| TPPlus1 | ../test_data/TPPlus1/Anon_0004_patient.xml |
| TPPlus1 (Direct) | ../test_data/TPPlus1 Direct/Anon_0005_patient.xml |
| TPPlus1 (FFP) | ../test_data/TPPlus1 FFP/Anon_0006_patient.xml |


| Reference Data | Location |
|----------------|----------|
| DB v2 | ../test_data/DBv2/reference.mat |
| DB v6 | ../test_data/DBv6/reference.mat |
| CoordinatedPlan | ../test_data/CoordinatedPlan/reference.mat |
| EnhancedReportsFinal | ../test_data/EnhancedReportsFinal/reference.mat |
| TPPlus1 | ../test_data/TPPlus1/reference.mat |
| TPPlus1 (Direct) | ../test_data/TPPlus1 Direct/reference.mat |
| TPPlus1 (FFP) | ../test_data/TPPlus1 FFP/reference.mat |

## Test Results


| Test | Summary | Result |
|------|---------|--------|
| 1 | Application Load | 1.7 sec |
| 2 | Code Analyzer Messages | 0 |
| 3 | Cumulative Cyclomatic Complexity | 861 |
| 4 | Archive Browse Time | 9.4 sec<br>36.9 sec<br>41.2 sec<br>38.9 sec<br>14.2 sec<br>5.0 sec<br>35.3 sec |
| 5 | CT/Structure/Dose Viewer Functional | Pass |
| 6 | Plan Information Parsed Correctly | Pass |
| 7 | DICOM Export Write Time | 32.0 sec<br>86.1 sec<br>89.4 sec<br>108.0 sec<br>64.4 sec<br>23.2 sec<br>150.8 sec |
| 8 | DICOM Files Import into MIM | Pass |
| 9 | DICOM File RMS Difference | 0.35 HU<br>0.00 Gy<br>0.01 voxels |
| 10 | Plan Selection Menu Functions Correctly | Pass |
| 11 | Documentation Exists | Pass |

## Code Coverage

The following table lists the percentage of code evaluated during unit testing for each executable. Note that submodule functions may not have high coverage rates by design, as they often contain additional features that are unused by this particular application.

| Function | Coverage |
|----------|----------|
| /Applications/MATLAB_R2016b.app/toolbox/localuserpath | 16.4% |
| dicom_tools/WriteDICOMDose | 69.1% |
| dicom_tools/WriteDICOMImage | 66.2% |
| dicom_tools/WriteDICOMStructures | 74.1% |
| dicom_tools/WriteDICOMTomoPlan | 98.4% |
| private/AddSubModulePaths | 75.0% |
| private/BrowsePatientArchive | 87.8% |
| private/ExportDICOM | 79.7% |
| private/InitializeUI | 100.0% |
| private/LoadVersionInfo | 88.5% |
| private/ParseConfigOptions | 92.3% |
| private/SelectPlan | 100.0% |
| tcs_plots/@ImageViewerImageViewer | 57.1% |
| tcs_plots/@ImageViewerInitialize | 28.6% |
| tcs_plots/@ImageViewerUpdate | 70.9% |
| tomo_extract/FindIVDT | 25.1% |
| tomo_extract/FindLegacyPlans | 61.5% |
| tomo_extract/FindPlans | 67.8% |
| tomo_extract/FindVersion | 75.6% |
| tomo_extract/LoadImage | 100.0% |
| tomo_extract/LoadLegacyImage | 100.0% |
| tomo_extract/LoadLegacyPlan | 100.0% |
| tomo_extract/LoadLegacyStructures | 87.1% |
| tomo_extract/LoadPlan | 98.5% |
| tomo_extract/LoadPlanDose | 100.0% |
| tomo_extract/LoadStructures | 83.0% |
| Event | 65.0% |
| TomoExport | 66.3% |