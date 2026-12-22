Everything in YOSINT belongs to a **project**: files, analysis runs, tags, exports and live cameras. Create one from the **Projects** page, give it a name and an optional description, and start [adding files](Adding-files).

## Roles

| Role | Can |
| --- | --- |
| **Owner** | Everything, plus add and remove members and delete the project. The person who created it. |
| **Editor** | Upload and download files, run analyses, tag, write notes, export, and add and manage cameras. |
| **Viewer** | Open everything, download and export, but change nothing. |

The project page shows your role next to its name.

## Sharing a project

The owner adds people from the **Members** section of the project page: enter their username and choose Editor or Viewer. Choosing again changes the role; removing a member takes their access away at once.

People who aren't members can't see the project at all, not even in search results.

## User accounts

The setup script creates the first admin account. Admins add more people in the Django admin (**Admin** in the menu), or can let anyone create an account from the login page by turning on **Allow signup** in [Global settings](Admin-Global-settings).

Admins (staff) also manage the server: [Global settings](Admin-Global-settings), the built-in [models](Models), and USB webcams. Being an admin doesn't give access to other people's projects in the web UI.

## Deleting

Deleting a file deletes its analysis runs and results too. Deleting a project deletes everything in it. Neither can be undone, so [export](Tags-search-and-export#exports) first if you might need it again.
