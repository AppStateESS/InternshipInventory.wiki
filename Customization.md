# Customization

This guide lists most of the features and settings that may need to be customized.

### Sign-On
The phpWebsite content management system supports local (stand-alone) accounts, and Shibboleth Single Sign-on. The authentication system is pluggable, so support for other authentication systems can be added.

### Domain Names
The primary domain name (its web address or URL) is configurable through code changes. This is used for the "From" address when Internship Inventory sends emails. Making this configurable through a settings UI is on our TODO list.

### Semesters / Terms
The default set of semesters are labelled: `Spring YYYY`, `Summer 1 YYYY`, `Summer 2 YYYY`, `Fall YYYY` (where YYYY is replaced with the four-digit year). These are stored in the `intern_term` table, and can be easily re-named. Adding additional terms is possible, but updates to the logic in `/class/Term.php` will be necessary to handle creating the terms in the correct order at the correct times of the year.

### PDF Contract Overlay
The internship contract PDF is customizable. Currently, you'll need to place your PDF file in /pdf directory, and modify InternshipContractPdfView.php to point to your document. The field locations ([x,y]-coordinates) are also located in this file.

### Workflow
The workflow states are listed in `class/WorkflowState/` and the corresponding transitions are in `class/WorkflowTransition/`. The states and transitions can be added to or updated to customize the workflow for your campus.

### Email Text
The main body text of emails that Internship Inventory sends are stored in `/templates/email/`. These templates can be easily modified to use whatever text is needed.

### Themes
The overall design and layout of the site is controlled by a phpWebsite theme. The default theme is a mobile-first responsive theme. It is purposefully made to be a neutral design in order to work for as many use cases as possible. To add your campus' logo and colors, please see the phpWebsite project's [theme documentation](https://github.com/AppStateESS/phpwebsite/wiki).