## How is it made?
The HOCR editor is built using the [HOCR-proofreader library](https://github.com/not-implemented/hocr-proofreader) and [material design templates](https://getmdl.io/components/index.html#buttons-section).

The HOCR-proofreader library allows a linked view of both the original image and the parallel HOCR text. <br>
The material design templates give the GUI a simple, smooth and user-friendly look.

## The GUI features
Depending to screen size, the page will display some buttons at the top of the page to better adapt the views to the user's necessity.
The top right buttons allow the user to import an HOCR file, to export and download the HOCR file and to save the changes on the repository.

Importing and exporting an HOCR file can be useful for working offline but especially for working with pull requests made by the users: if an user wants to contribute to a repository by correcting a bad HOCR file, he can do that by modifying the HOCR file in this editor, exporting it, uploading the exported file in a new pull request, that, if the owner approves it, is saved in the main repository.
Import function can be useful for the owner for checking users' requested changes in pull requests that involves HOCR files.

# How is it interfaced with gitea's structure?
The HOCR editor is hosted by the NGINX server that gets HTML, CSS and JS files from a local folder, and these can be accessed only through the main website, because for working the editor the references to a HOCR file and to the relative images, and those references are available only from the main page of the repository; for that reason the link for the editor is only placed there.
The editor is called through a GET request that has the following parameters:
 - `repoId`used as a reference to the repository for getting the raw data for the editor