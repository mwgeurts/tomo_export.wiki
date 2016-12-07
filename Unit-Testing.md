The principal features of the TomoTherapy Patient Archive DICOM Export Tool have been tested between versions for a set of test suites to determine if regressions have been introduced which may effect the results. These results are summarized below, grouped by test suite. Note that pre-releases have not been included in this unit testing. 

Unit testing was performed using an automated test harness developed to execute each unit test stored in `UnitTest()` and, where relevant, compare the results to pre-validated reference data.  Refer to the documentation `UnitTest()` for a description and conditions of each unit test and `UnitTestHarness()` for details on how the unit test is executed for each software version and test suite.  Each Unit Test is referenced to one or more [[Requirements]] through the [[Traceability Matrix]] using the Test ID.

Unit tests developed for performance requirements are separated from functional or interface tests (even if they execute the same code) to allow the performance metric, typically time to execute, to be reported in addition to the conventional Pass/Fail test outcome.  The purpose of this, along with the cyclomatic complexity and code analyzer summary unit tests (which uniquely do not trace to a requirement) are to not only test unit test passing but to also help identify poor coding practices.  Performance tests that pass requirement but are significantly worse than prior versions of the application are further analyzed for refactoring opportunities to maintain code simplicity.

## Contents

* [System Configuration](#system-configuration)
* [DB v2 Test Suite Results](#db-v2-test-suite-results)
* [DB v6 Test Suite Results](#db-v6-test-suite-results)
* [CoordinatedPlan Test Suite Results](#coordinatedplan-test-suite-results)
* [EnhancedReportsFinal Test Suite Results](#enhancedreportsfinal-test-suite-results)
* [TPPlus1 Test Suite Results](#tpplus1-test-suite-results)
* [TPPlus1 (Direct) Test Suite Results](#tpplus1-(direct)-test-suite-results)
* [TPPlus1 (FFP) Test Suite Results](#tpplus1-(ffp)-test-suite-results)
* [Code Coverage](#code-coverage)

## Test System Configuration

Computation times are documented based on the following system configuration and reflect elapsed real time (as opposed to CPU time). Note, other hardware configurations may also be run during compatibility testing.

| Specification | Configuration |
|----|----|
| Operating System | Mac OS X 10.12.1 |
| Processor | Intel(R) Core(TM) i7-5557U CPU @ 3.10GHz |
| Frequency | 3100 MHz |
| Number of Cores | 2 |
| Memory | 17.76 GB (0.94 GB available) |
| Graphics Card | No compatible GPU device found |
| Graphics Total Memory | |
| Graphics Memory Available | |
| CUDA Version | |
| MATLAB Version | R2016b |

## DB v2 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/DBv2/Anon_0007.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 1.9 sec | 1.9 sec | 1.0 sec | 2.3 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully<sup>1</sup> | N/A | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 0.3 sec | 11.5 sec | 16.3 sec | 26.3 sec |
| 7 | CT/Structure/Dose Viewer Functional | N/A | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | N/A | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | N/A | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 0.5 sec | 30.6 sec | 47.9 sec | 37.6 sec |
| 11 | DICOM Files Import into MIM | N/A | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | N/A | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | N/A | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |

<sup>1</sup>Prior to version 1.0.5, legacy patient archives were not supported

## DB v6 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/DBv6/Anon_0002_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.7 sec | 1.1 sec | 1.0 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully<sup>1</sup> | N/A | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 0.9 sec | 21.5 sec | 21.4 sec | 46.0 sec |
| 7 | CT/Structure/Dose Viewer Functional | N/A | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | N/A | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | N/A | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 0.3 sec | 57.3 sec | 85.6 sec | 63.4 sec |
| 11 | DICOM Files Import into MIM | N/A | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | N/A | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | N/A | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |

<sup>1</sup>Prior to version 1.0.5, legacy patient archives were not supported

## CoordinatedPlan Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/CoordinatedPlan/Anon_0001_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 1.0 sec | 0.8 sec | 1.2 sec | 0.9 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 19.3 sec | 22.3 sec | 14.4 sec | 60.7 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 97.1 sec | 70.9 sec | 94.7 sec | 134.1 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |


## EnhancedReportsFinal Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/EnhancedReportsFinal/Anon_0003_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.6 sec | 0.9 sec | 1.1 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 26.3 sec | 21.7 sec | 18.8 sec | 52.6 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 67.2 sec | 82.3 sec | 94.6 sec | 78.7 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |


## TPPlus1 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/TPPlus1/Anon_0004_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.8 sec | 0.9 sec | 0.9 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 17.4 sec | 21.7 sec | 21.1 sec | 22.6 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 49.2 sec | 48.6 sec | 70.4 sec | 54.4 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |


## TPPlus1 (Direct) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/TPPlus1 Direct/Anon_0005_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.6 sec | 0.9 sec | 0.8 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully<sup>2</sup> | N/A | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 4.0 sec | 7.3 sec | 6.0 sec | 7.8 sec |
| 7 | CT/Structure/Dose Viewer Functional | N/A | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | N/A | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | N/A | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 1.3 sec | 13.3 sec | 16.5 sec | 13.8 sec |
| 11 | DICOM Files Import into MIM | N/A | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | N/A | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | N/A | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |

<sup>2</sup>Prior to version 1.0.5, TomoDirect was not supported

## TPPlus1 (FFP) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Documents/TomoTherapy/Archive DICOM Export Project/tomo_export/../test_data/TPPlus1 FFP/Anon_0006_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.8 sec | 0.9 sec | 1.1 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 462 | 609 | 726 | 770 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 47.1 sec | 42.8 sec | 66.4 sec | 60.1 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 78.3 sec | 83.6 sec | 216.8 sec | 155.2 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass | Pass |


## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 | Version&nbsp;1.2.0 |
|----|----|----|----|----|
| Event | 65.0% | 65.0% | 65.0% | 65.0% |
| FindIVDT | 25.6% | 25.3% | 25.3% | 25.3% |
| FindLegacyPlans |   | 61.5% | 61.5% | 61.5% |
| FindPlans | 61.5% | 62.8% | 62.8% | 65.4% |
| FindVersion | 91.2% | 82.2% | 82.2% | 82.2% |
| InitializeViewer | 32.1% | 32.1% | 32.1% | 32.1% |
| LoadImage | 111.9% | 109.3% | 109.3% | 108.9% |
| LoadLegacyImage |   | 104.6% | 104.6% | 104.6% |
| LoadLegacyPlan |   | 102.3% | 103.5% | 103.5% |
| LoadLegacyStructures |   | 86.4% | 86.4% | 84.9% |
| LoadPlan | 96.3% | 96.4% | 98.9% | 96.9% |
| LoadPlanDose | 103.6% | 103.6% | 103.6% | 103.6% |
| LoadStructures | 83.0% | 82.3% | 82.3% | 83.7% |
| LoadVersionInfo | 88.5% | 88.5% | 88.5% | 88.5% |
| TomoExport | 85.0% | 90.7% | 91.9% | 91.9% |
| UpdateViewer | 70.0% | 70.0% | 70.0% | 69.1% |
| WriteDICOMDose | 64.5% | 73.8% | 66.3% | 69.1% |
| WriteDICOMImage | 64.5% | 65.4% | 62.9% | 66.2% |
| WriteDICOMStructures | 72.6% | 81.4% | 72.6% | 74.1% |
| WriteDICOMTomoPlan |   |   | 98.4% | 98.4% |