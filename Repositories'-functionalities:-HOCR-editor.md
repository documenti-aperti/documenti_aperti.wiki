## How is it made?
The HOCR editor is built using the [HOCR-proofreader library](https://github.com/not-implemented/hocr-proofreader) and [material design templates](https://getmdl.io/components/index.html#buttons-section).

The HOCR-proofreader library allows a linked view of both the original image and the parallel HOCR text. <br>
The material design templates give the GUI a simple, smooth and user-friendly look.

## The GUI features
Depending to screen size, the page will display some buttons at the top of the page to better adapt the views to the user's necessity.
The top right buttons allow the user to import an HOCR file, to export and download the HOCR file and to save the changes on the repository.

Importing and exporting an HOCR file can be useful for working offline but especially for working with pull requests made by the users: if an user wants to contribute to a repository by correcting a bad HOCR file, he can do that by modifying the HOCR file in this editor, exporting it, uploading the exported file in a new pull request, that, if the owner approves it, is saved in the main repository.
Import function can be useful for the owner for checking users' requested changes in pull requests that involves HOCR files.