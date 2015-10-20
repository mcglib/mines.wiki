# Overview

This document describes how McGill Library leveraged their EZproxy service to implement the MINES survey.

# EZproxy at McGill

* McGill Library uses a OCLC-hosted implementation of EZproxy.
* E-resources are proxied by adding the EZproxy prefix to the e-resource URL, ex: http://proxy.library.mcgill.ca/login?url=http://www.oxfordreference.com/  
* Most access to e-resources occurs through a proxied URL. E-resource access is provided through our discovery layer (WorldCat Local) and through our web site (subject guides, resource pages, database a-z listing, etc), where all e-resource links are proxied. In addition, users using our link resolver to access e-resources through third-party vendor platforms (ex Google Scholar, ProQuest Central, etc) will also use proxied links.
* EZproxy uses McGill Shibboleth service to authenticate users. However, EZproxy is configured so that users who are accessing e-resources from the campus network (defined as a set number of IP ranges that correspond to our campus network) are not prompted to authenticate and are passed through to the e-resource.
* Most of our e-resources also use IP-authentication to provide access to users who are on the McGill network. This means that users can access e-resources without making use of a proxied URL by using bookmarks, search engines, etc to access the e-resource while on the McGill network.

# Using EZproxy to implement the MINES survey

* Using the 'banner' functionality in EZproxy to direct users to survey mechanism, one can configure EZproxy to display a 'banner' page at the start of each EZproxy session, i.e. whenever someone accesses a proxied resource for the first time during their current browser session. This banner is a standard web page that is typically used to display a welcome message, terms-of-use statements, or any other information that a Library may want users to view before continuing on to an e-resource.

* We created a banner web page (which does not display to the user) but that redirects users to our survey mechanism.

[Assessment Centre > MINES Implementation Documentation > MINES display.png]

source file: MINES_display-2.pptx

# Details on configuring EZproxy to direct users to survey mechanism

## How to enable banner for shibboleth users and excluded users

### Step 1: Create a file called "survey.txt" which contains the following text

    ExcludeIPBanner survey.htm

### Step 2: Modify these files 

**scp.oclc.org:expert/ezproxy.cfg**

Under "IncludeIP 0.0.0.0-255.255.255.255", append the following line

    IncludeFile survey.txt

**scp.oclc.org:expert/shibuser.txt**

At the very first line of the file, prepend the following line

    Banner survey.htm

## How to create the survey.htm file

The following is the HTML code for the survey.htm file that we used. The file uses http refresh to redirect the user to our survey mechanism. Note that the file also escapes the resource URL before passing it through.

`<html>`
	`<head>`
		`<script type="text/javascript">`
			`window.location="http://hostname/mines?url=" + escape("^C");`
		`</script>`
		`<meta http-equiv="refresh" content="0; url=http://hostname/mines?url=^C">`
	`</head>`
	`<body>`
		`<a href="^C">Continue to resource</a>`
	`</body>`
`</html>`

## How to load the survey.htm file onto the EZproxy server

Upload the survey.htm file to scp.oclc.org:expert/docs/

## Additional considerations for hosted EZproxy

This section may be too detailed. Is the "additional considerations" section better suited elsewhere (GitHub)?

McGill Library uses OCLC Hosted EZproxy's "Self Service" functionality which enables McGill staff to make changes to EZproxy files and put these changes into production. If access to the Self Service option is not available at your institution, OCLC will have to implement the changes to the EZproxy files on your behalf. In either case, it would be advisable to inform OCLC of an implementation of MINES ahead of production to ensure OCLC staff are available to bring the EZproxy server back online in the unlikely event of it going down.

Preproduction EZproxy testing for off-campus users is currently not available to Shibboleth institutions. This meant McGill staff were only able to test on-campus behaviour of the MINES survey in preproduction. In EZproxy production, the addition of Shibboleth to the MINES process did not create any problems.

Additional considerations when implementing MINES with EZproxy Self Service:

    Take complete backups of all EZproxy files prior to making changes and only work on copies of your files.
    Transfer new files (survey.txt, shibuser.txt, banner.htm, etc.) and ensure they are in place on the EZproxy server before transferring the modified ezproxy.cfg file as the last step in the process. If ezproxy.cfg references files which are not present, this might cause the server to go down.
    Once all files are in place, push changes to preproduction. Upon receiving confirmation of changes for preproduction, use the preproduction EZproxy URL prefix to test resources on campus (check log files if necessary). Successful URL resolution confirms the preproduction server did not encounter problems with the changes.
    When preproduction is functional, live production of MINES is now possible. If live MINES implementation is not yet desired, be sure to return the ezproxy.cfg and shibuser.txt files to their original states so the MINES/Banner process is not accidentally invoked if changes are made to regular database stanzas. Hashing-out the "IncludeFile survey.txt" and "Banner survey.htm" lines would suffice:
            ezproxy.cfg #IncludeFile survey.txt
            shibuser.txt #Banner survey.htm
            Remember to push these changes back to preproduction

    When live MINES implementation is desired, following preproduction activation, push changes to production. When the EZproxy server restarts and confirmation is received, testing of MINES is possible
    For testing purposes, an initial N rate was set at N=2 for a short period of time to confirm survey data was being received. The N rate can be modified as required once MINES is live

# Survey mechanism

Our survey mechanism is a locally-hosted web application that performs two functions:

Determining if survey should be displayed: The survey mechanism maintains a count of EZproxy sessions, and only displays the survey for every Nth session. N is chosen to ensure that you have sufficient response rate. After reviewing our e-resource usage statistics, we started with N=200 so that the survey would display for every 200th EZproxy session. Our plan is to review our response rate over time and adjust N as needed to ensure adequate sample for the MINES analysis.

Users who are shown the survey are taken to the resource only after they have completed and submitted the survey. All other sessions are passed through to the requested resources.

Note: survey mechanism should have a pass-through mode, i.e. N=0 means that survey is never displayed

Displaying and capturing survey results: The survey mechanism display the survey questions as a single-page web form, collects the responses submitted by the user, and then directs them to the e-resource.

# Details and source code
Further details and source code for survey mechanism are available at: https://github.com/mcglib/mines
