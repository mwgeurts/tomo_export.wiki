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
| Memory | 14.26 GB (3.17 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (924 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## DB v2 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/DBv2/Anon_0007.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.6 sec | 0.7 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 0.2 sec | 23.1 sec |
| 7 | CT/Structure/Dose Viewer Functional | Fail | Pass |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 79.6 sec |
| 11 | DICOM Files Import into MIM | Fail | Pass |
| 12 | DICOM Files Identical to TPS | Fail | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## DB v6 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/DBv6/Anon_0002_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.6 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Fail | Pass |
| 6 | Browse Callback Load Time | 0.3 sec | 37.8 sec |
| 7 | CT/Structure/Dose Viewer Functional |  | Pass |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 149.8 sec |
| 11 | DICOM Files Import into MIM |  | Pass |
| 12 | DICOM Files Identical to TPS |  | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## CoordinatedPlan Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/CoordinatedPlan/Anon_0001_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 37.2 sec | 41.0 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 148.8 sec | 149.3 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## EnhancedReportsFinal Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/EnhancedReportsFinal/Anon_0003_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 37.3 sec | 38.1 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 152.8 sec | 144.3 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/TPPlus1/Anon_0004_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 10.4 sec | 11.7 sec |
| 7 | CT/Structure/Dose Viewer Functional |  Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 53.8 sec | 55.1 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 (Direct) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/TPPlus1 Direct/Anon_0005_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.7 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Fail | Pass |
| 6 | Browse Callback Load Time | 1.9 sec | 3.3 sec |
| 7 | CT/Structure/Dose Viewer Functional | Fail | Pass |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 14.1 sec |
| 11 | DICOM Files Import into MIM | Fail | Pass |
| 12 | DICOM Files Identical to TPS | Fail | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 (FFP) Test Suite Results

| Input Data | Value |
|------------|-------|
| Patient Archive | ../test_data/TPPlus1 FFP/Anon_0006_patient.xml |

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.5 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 44.4 sec | 47.4 sec |
| 7 | CT/Structure/Dose Viewer Functional | Pass | Pass |
| 8 | Plan Information Parsed Correctly | Pass | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 190.1 sec | 194.9 sec |
| 11 | DICOM Files Import into MIM | Pass | Pass |
| 12 | DICOM Files Identical to TPS | Pass | Pass |
| 13 | Plan Selection Menu Functions Correctly | Fail | Fail |
| 14 | Documentation Exists | Pass | Pass |


## Code Coverage

| Function | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|
| Event | 60.0% | 60.0% |
| FindIVDT | 24.2% | 24.0% |
| FindPlans | 59.0% | 59.0% |
| FindVersion | 85.3% | 73.3% |
| InitializeViewer | 22.2% | 22.2% |
| LoadImage | 85.3% | 84.0% |
| LoadPlan | 81.3% | 81.7% |
| LoadPlanDose | 85.2% | 85.2% |
| LoadStructures | 69.5% | 68.8% |
| LoadVersionInfo | 84.6% | 84.6% |
| TomoExport | 66.4% | 69.8% |
| UpdateViewer | 58.0% | 58.0% |
| WriteDICOMDose | 55.3% | 61.1% |
| WriteDICOMImage | 55.5% | 55.3% |
| WriteDICOMStructures | 54.8% | 60.2% |