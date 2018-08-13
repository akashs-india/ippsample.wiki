




# Google Summer of Code 2018
# The Linux Foundation | OpenPrinting
# Project: Enhancements for Ipptool


***


## Acknowledgements

Working as a student in the Enhancement for Ipptool project under The Linux Foundation as part of GSOC’18 has been a great learning experience for which I would like to thank Google and The Linux Foundation.

I would like to thank my mentors in the project whose guidance has played a key role in the work completed in the given time frame. I would also like to thank Michael Sweet who has been very helpful by sharing his immense knowledge in the field and guiding me throughout the project.

Last but not the least I would like to thank my family, seniors/friends who have motivated me to work hard in the project.

***

## Project Details


**Student**:          Akash Sharma

**Organisation**: The Linux Foundation


**Mentors**: 
* Smith Kennedy 
* Danny Brennan 
* Ira McDonald 
* Aveek Basu

***

## Project Abstract

Ipptool is a command line tool that is used to send requests to ipp printers and receive their responses,etc. It can be used to test and find out the various functionalities of the printers. 

This project involves the task of enhancing the ipptool which includes writing ipptool scripts in order to cover operations and attributes that are required by the IPP Everywhere standard and  have not been yet tested by the IPP Everywhere Self-Certification process.

Besides this it involves scripts for various other IPP Specifications for the developers.
***
## Work done in Project
As planned at the beginning of the project I’ve worked on writing various ipptool scripts that include tests for various ipp extensions, services, etc. The objective has been to cover as many operations and attributes required by the IPP Everywhere standard. 

There were a total of 9 sub-projects that were completed wherein each sub-project was an ipptool script containing various tests. 
The detailed description about each of the sub-projects completed, how I went about completing the sub-projects and the knowledge required for the same is explained in the rest of the document.

The 9 sub-projects were test files for the following topics: 

1. RFC 8011: IPP/1.1 Model and Semantics
1. RFC 3998: IPP Job and Printer Administrative Operations
1. RFC 3380: IPP: Job and Printer Set Operations
1. PWG 5100.21-2017: IPP 3D Printing Extensions v1.0 (3D)
1. PWG 5100.17-2014: IPP Scan Service
1. PWG 5100.15-2014: IPP FaxOut Service
1. PWG 5100.16-2013: IPP Transaction-Based Printing Extensions
1. Test Files for PWG 5100.2-2001: "output-bin" attribute extension
1. PWG 5100.8-2003: IPP "-actual" attributes

***
## Code Link

**Link to pull request containing entire work done as part of GSoC 2018**: https://github.com/istopwg/ippsample/pull/158

***
## Getting Started- Gaining the required knowledge

The initial phase in the project involved gaining the required information necessary to be able to write ipptool scripts that involve tests to cover the various operations and attributes required by the IPP standard.
For the same I had gone through the documentation and ipptool source code available to understand the Ipp protocol, Ipptool, ipptool script syntax, etc.

The resources that turned out to be most useful in gaining the basic understanding are as follows:
* RFC 8011: Ipp models and semantics - https://tools.ietf.org/html/rfc8011
* Ipptool Man-page                                 - https://www.cups.org/doc/man-ipptool.html
* Ipptool file Syntax                                 - https://www.cups.org/doc/man-ipptoolfile.html?TOPIC=Man+Pages

## Writing Ipptool Scripts

Once the basic knowledge about various topics mentioned above had been gained, I proceeded with the different sub-projects which involved writing the ipptool scripts. 
For each sub-project there was a document describing the various attributes and operations that were to be tested.

Details about each sub-project and a link to the documentations used have been given below.

### Test File for RFC 8011: IPP/1.1 Model and Semantics 

A test file, ipp-1.1.test, already existed that included some tests based on RFC 8011. The various additions and changes made in the file include:

1. Added checks for operations expected to exist in pairs (Hold-Job & Release-Job, etc)
1. Added EXPECT statements for the different job-template-attributes to check syntax and range. I have tried to cover almost all the values.
1. Wrote tests for operations Hold-Job, Release-Job, Pause-Printer, Resume-Printer, Create-Job with hold-job-until attribute, etc
1. Added Print-Job tests for the values of different job template attributes.

**Document used for reference**: https://tools.ietf.org/html/rfc8011
***
### Test File for RFC 3998: IPP Job and Printer Administrative Operations
Test files include tests to test :
1. Different printer and job operations. I have tested these operations and verified them by using the responses to print-job operations in addition to these operations.
1. Tests for Conformance Requirement Dependencies for Operations
1. Conformance Requirement Dependencies for the "job-state-reasons"- job-suspended.
1. Tests for the printer-state-reasons attribute.

**Documentation used for reference**: https://tools.ietf.org/html/rfc3998

A probable minor error in the file is being currently tracked here: https://github.com/istopwg/ippsample/issues/151
***
### Test File for RFC 3380: IPP Job and Printer Set Operations
The test file includes:
1. Test to test the new operations defined.
1. Tests for the different printer description attributes.
1. Tests for the job-message-from-operator and printer-message-from-operator attributes.
1. Tests for conforming conditional existence of Get-Printer-Supported-Values operations, printer-message-date-time attribute and also the delete-attribute out-of-bound value.

**Documentation used for reference**: https://tools.ietf.org/html/rfc3380
***
### Test File for PWG 5100.21-2017: IPP 3D Printing Extensions v1.0 (3D)

There was already a test file, ipp-3d.test, consisting of a tests for this specification. The additions made to file include tests to test the (not already covered):
1. Printer-description attributes 
1. Operations
1. Different values for the job template attributes, etc.

**Documentation used for reference**: https://ftp.pwg.org/pub/pwg/candidates/cs-ipp3d10-20170210-5100.21.pdf
***
### Test File for PWG 5100.17-2014: IPP Scan Service
The test file includes:
1. Tests to check the support for the different printer description attributes and job description attributes of the IPP scan service. 
1. Tests for testing the Get-Next-Document-Data operation of the service 
1. Print-job tests along with the destination-uri attribute to specify a particular destination for the scan job.

**Documentation used for Reference**: https://ftp.pwg.org/pub/pwg/candidates/cs-ippscan10-20140918-5100.17.pdf
***
### Test File for PWG 5100.15-2014: IPP FaxOut Service

The test file includes tests for the following:
1. The printer description attributes by using the get-printer-attributes and the expect statements. For attributes that were based on multiple conditions, separate get-printer-attributes and skip-if-not-defined statements have been used.
1. Tests for the job description attributes using get-job-attributes operation.
1. Test for the new operation: Add-Document-Image
1. Print-Job test using destination uris

**Documentation used for Reference**: https://ftp.pwg.org/pub/pwg/candidates/cs-ippfaxout10-20140618-5100.15.pdf
***
### Test File for PWG 5100.16-2013: IPP Transaction-Based Printing Extensions
The test file contains:
1. Conformance tests for PWG 5100.16-2013 IPP Transaction-Based Printing Extensions 
1. Print-job tests with the different job template attributes like print-scaling, job-accounting-user-id and job-account-type.

**Documentation used for Reference**:  https://ftp.pwg.org/pub/pwg/candidates/cs-ipptrans10-20131108-5100.16.pdf
***
### Test File for PWG 5100.2-2001: "output-bin" attribute extension
The test file contains:
1. Get-Printer-Attributes test to test the printer description attributes ( output-bin-default, output-bin-supported )
1. Print-Job tests to use the output-bin job template attributes to send jobs to the different output-bins of the printer.

**Documentation used for Reference**: https://ftp.pwg.org/pub/pwg/candidates/cs-ippoutputbin10-20010207-5100.2.pdf
***
### Test File for PWG 5100.8-2003: IPP "-actual" attributes

The test file contains:
1. Test to test the OPTIONAL “-actual” set of Job Description attributes that correspond to Job Template attributes defined in IPP.
1. Various test such as Print-Job, get-jobs (for not-completed jobs), get-jobs (for completed jobs) and get-job-attributes test have been used in the process.

**Documentation used for Reference**: https://ftp.pwg.org/pub/pwg/candidates/cs-ippactuals10-20030313-5100.8.pdf
***
## Work to be done
1. Test file for PWG 5100.18-2015: IPP Shared Infrastructure Extensions (INFRA)
1. Provide a way to run a subset of tests
***
## Conclusion:

The above mentioned tasks had been completed in the given time frame. The project was a great learning experience and was a great way to contribute to the open source community. I feel, I have realized all my expectations that I had from the project when I started and thanks to all those who have helped me in the same.

