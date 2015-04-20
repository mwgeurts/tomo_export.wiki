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
| Operating System | Mac OS X 10.10.3 |
| Processor | Intel(R) Core(TM) i7-4771 CPU @ 3.50GHz |
| Frequency | 3500 MHz |
| Number of Cores | 4 |
| L2 Cache (per core) | 256 KB |
| Memory | 14.56 GB (2.59 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (453 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## DB v2 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/DBv2/Anon_0007.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 0.2 sec | 20.5 sec | 22.1 sec |
| 7 | CT/Structure/Dose Viewer Functional<sup>1</sip> |  |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 83.0 sec | 79.8 sec |
| 11 | DICOM Files Import into MIM | Fail | Pass | Pass |
| 12 | DICOM Files Identical to TPS |  Fail | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |

<sup>1</sup>Prior to version 1.0.5, legacy patient archives were not supported

## DB v6 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/DBv6/Anon_0002_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Fail | Pass | Pass |
| 6 | Browse Callback Load Time | 0.3 sec | 36.9 sec | 37.7 sec |
| 7 | CT/Structure/Dose Viewer Functional<sup>1</sip> |  | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Fail | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 165.9 sec | 167.4 sec |
| 11 | DICOM Files Import into MIM | Fail | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Fail | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |

<sup>1</sup>Prior to version 1.0.5, legacy patient archives were not supported

## CoordinatedPlan Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/CoordinatedPlan/Anon_0001_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 40.4 sec | 41.5 sec | 44.7 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 172.3 sec | 172.6 sec | 244.0 sec |
| 11 | DICOM Files Import into MIM |  Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |


## EnhancedReportsFinal Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/EnhancedReportsFinal/Anon_0003_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 41.0 sec | 41.3 sec | 41.0 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 176.1 sec | 175.4 sec | 219.4 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |


## TPPlus1 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/TPPlus1/Anon_0004_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 10.5 sec | 11.9 sec | 11.5 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 60.4 sec | 61.8 sec | 82.5 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |


## TPPlus1 (Direct) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/TPPlus1 Direct/Anon_0005_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully<sup>2</sup> | Fail | Pass | Pass |
| 6 | Browse Callback Load Time | 1.9 sec | 3.0 sec | 3.0 sec |
| 7 | CT/Structure/Dose Viewer Functional | Fail | Pass |  Pass |
| 8 | Plan Information Parsed Correctly | Fail | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 15.7 sec | 17.7 sec |
| 11 | DICOM Files Import into MIM | Fail | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Fail | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |

<sup>2</sup>Prior to version 1.0.5, TomoDirect was not supported

## TPPlus1 (FFP) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | /Users/mwgeurts/Box Sync/TomoTherapy/Archive DICOM Export Project/test_data/TPPlus1 FFP/Anon_0006_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 | 734 |
| 5 | Browse Loads Data Successfully | Pass | Pass | Pass |
| 6 | Browse Callback Load Time | 47.8 sec | 50.2 sec | 49.2 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass | Pass |
| 10 | DICOM Export Write Time | 212.9 sec | 216.7 sec | 366.3 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass  | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass | Pass |


## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.0.5 | Version&nbsp;1.1.0 |
|----|----|----|----|
| Event | 60.0% | 60.0% | 60.0% |
| FindIVDT | 24.2% | 24.0% | 24.0% |
| FindLegacyPlans |   | 59.0% | 59.0% |
| FindPlans | 59.0% | 59.0% | 59.0% |
| FindVersion | 85.3% | 73.3% | 73.3% |
| InitializeViewer | 22.2% | 22.2% | 22.2% |
| LoadImage | 85.3% | 84.0% | 84.0% |
| LoadLegacyImage |   | 77.8% | 77.8% |
| LoadLegacyPlan |   | 85.3% | 86.2% |
| LoadLegacyStructures |   | 68.7% | 68.7% |
| LoadPlan | 81.3% | 81.7% | 85.4% |
| LoadPlanDose | 85.2% | 85.2% | 85.2% |
| LoadStructures | 69.5% | 68.8% | 68.8% |
| LoadVersionInfo | 84.6% | 84.6% | 84.6% |
| TomoExport | 66.4% | 69.8% | 69.0% |
| UpdateViewer | 58.0% | 58.0% | 58.0% |
| WriteDICOMDose | 55.3% | 61.1% | 54.8% |
| WriteDICOMImage | 55.5% | 55.3% | 53.1% |
| WriteDICOMPlan |   |   | 69.6% |
| WriteDICOMStructures | 54.8% | 60.2% | 55.3% |