The following content provides information to help users troubleshoot issues with this application as well as known resolutions to common problems.  If you continue to experience difficulties, contact the [author](mailto:mark.w.geurts@gmail.com) or submit your question or bug to the [Issues Tracker](../issues).

## Contents

* [Matching IVDT was not Found](#matching-ivdt-was-not-found)
* [Application Log](#application-log)

## Matching IVDT was not Found

When loading plans, it may be the case that the tool cannot identify which IVDT was used for the plan.  When this occurs, the tool will search for all available imaging equipment archives and display a selection dialog box allowing the user to choose one.  __For the purposes of DICOM export it does not matter which IVDT is selected.__

If the tool cannot find any imaging equipment archives, an error will be displayed stating _An IVDT was not found for UID_, followed by the imaging equipment UID specified for the plan.  If this occurs, copy an imaging equipment archive (just the files, not the folder structure) into the patient archive directory and try again.

## Application Log

This application records key input parameters and results to a log.txt file using the `Event()` function. The log is the most important route to troubleshooting errors encountered by this application. Each new event is appended to this file.  The log is formatted as three tab-separated columns; the first contains the local date and time (YYYY-MM-DD hh:mm:ss format), the second is the event type, and the third is the event text.  The event types are listed in the following table:

| Event | Description |
|------------|-------------|
| INIT | The first event logged when the application is first initialized. Includes the application name, version, author, operating system, MATLAB version, Java version, and GPU card information (if available) |
| INFO | Most events are informative events, which occur during regular execution of the application code. |
| WARN | Warning events log unexpected but recoverable actions that occur during application execution. |
| ERROR | Error events are accompanied with a MATLAB exception getting thrown.  The contents of an error log event typically include the file trace captured by the function call `getReport(MException, 'extended', 'hyperlinks', 'off')` |
| UNIT | Unit testing events record additional information captured during automated unit testing. These events do not occur during typical application use. |
| CHCK | Check code events are recorded when Code Analyzer Messages are identified during the `checkcode()` unit test. |