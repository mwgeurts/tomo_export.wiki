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
| Memory | 15.28 GB (1.51 GB available) |
| Graphics Card | GeForce GTX 780M |
| Graphics Memory | 4096 MB (310 MB available) |
| CUDA Version | 3.0 |
| MATLAB Version | R2014b |

## DB v2 Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.7 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 0.2 sec | 19.5 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 67.9 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## DB v6 Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Fail | Pass |
| 6 | Browse Callback Load Time | 0.3 sec | 33.8 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 135.7 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## CoordinatedPlan Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 36.8 sec | 663.0 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 153.1 sec | 152.8 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## EnhancedReportsFinal Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.6 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 38.3 sec | 38.6 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 154.6 sec | 155.6 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 9.5 sec | 11.9 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 50.0 sec | 51.3 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Pass | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 (Direct) Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.5 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Fail | Pass |
| 6 | Browse Callback Load Time | 1.9 sec | 3.2 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Fail | Pass |
| 10 | DICOM Export Write Time | 0.1 sec | 13.5 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
| 13 | Plan Selection Menu Functions Correctly | Fail | Pass |
| 14 | Documentation Exists | Pass | Pass |


## TPPlus1 (FFP) Test Suite Results

| Input Data | Value |
|------------|-------|

| ID | Test Case | Version&nbsp;1.0 | Version&nbsp;1.0.5 |
|----|----|----|----|
| 1 | Application Loads Successfully | Pass | Pass |
| 2 | Application Load Time | 0.6 sec | 0.6 sec |
| 3 | Code Analyzer Messages | 0 | 0 |
| 4 | Cumulative Cyclomatic Complexity | 470 | 617 |
| 5 | Browse Loads Data Successfully | Pass | Pass |
| 6 | Browse Callback Load Time | 41.7 sec | 45.1 sec |
| 7 | CT/Structure/Dose Viewer Functional |  |  |
| 8 | Plan Information Parsed Correctly | Fail | Pass |
| 9 | DICOM Export Writes Files Successfully | Pass | Pass |
| 10 | DICOM Export Write Time | 177.2 sec | 178.6 sec |
| 11 | DICOM Files Import into MIM |  |  |
| 12 | DICOM Files Identical to TPS |  |  |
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