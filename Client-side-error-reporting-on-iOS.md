On SimplyE and Open eBooks for iOS we log notable error situations to a third party service ([Crashlytics](https://firebase.google.com/docs/crashlytics)) via a collection of functions in the [NYPLErrorLogger](https://github.com/NYPL-Simplified/Simplified-iOS/blob/develop/Simplified/NYPLErrorLogger.swift) class. This document explains how to use those functions effectively.

# Privacy Considerations

**All data collected are anonymous**. There's no way for us to connect any data points in Crashlytics to a physical user. For example, the barcode is hashed one-way, making it impossible for us to derive the original value from the hashed value.

# Objectives

The reason for reporting and recording error situations if to allow developers to fix them. Analyzing user behaviors is outside of the scope of this system. 

We'd like to use the [data in Crashlytics](https://console.firebase.google.com/project/simplye-nypl/crashlytics/app/ios:org.nypl.labs.SimplyE/issues) in mainly 2 ways:
1. by looking at the mass of reported errors proactively: usually this means to spot trends or spikes and address the more frequent/critical errors;
2. from a specific support incident filed by a user, identify the related error report on Crashlytics: these incidents are reported by individual patrons to our customer care team. 

# Platform Restrictions

Crashlytics makes available to searches only a few fields of an error report:
- the domain of the reported NSError aka "Summary" (a string)
- its code (an integer)
- the associated userID (the hashed barcode or username)

Crashlytics also groups errors that have the same domain AND code into one single error report.

# How to Report Errors for Great Success

1. Provide a summary that will help developers identify the error, its cause and important context

For example, if you need to log a book download error, the summary should include (hopefully obviously) something about book download failure, but also why did it fail if possible (e.g. network error? parsing error? file system error?) and for context the book distributor, because often times that's how those errors are reported to us.

[WIP]