The front-end part of the project is composed mainly by a fork of the original [Gitea](https://github.com/go-gitea/gitea) project, proxied by a NGINX server and modified for the request that we had, or rather, to create a web platform able to give to users the ability to upload images that contain text, and convert them in a readable PDF file. 

## Using Gitea functionalities
As you know [Gitea](https://github.com/go-gitea/gitea) offers as an alternative for GitHub and other popular code hosting services, so it implements the same structure as they does. In fact it has repositories, issues, pull requests, branches, forks, mirrors... and more. We tried to redesign the use of those functionality according to our requirements.

### Repositories
We intended every repository as a document, so every time we refer to a document we are speaking about a repository. 
If a document is composed by more chapters the user should create as many repositories as the number of chapters of the document, adding the suffix "chapter_x" where x is the number of the chapter starting by zero. (zero should be used only if the document has an introduction, a biography etc etc)

#### The structure of repositories
So, first of all, we needed to define a structure for every document (identified as a repository), so that every repository is made of 4 folders:
 - `raw_data`, which contains the raw images of a document
 - `images`, which contains the elaborated images
 - `hocr`, which contains the HOCR files created by elaboration 
 - `pdf_complete`, which contains a PDF file created by the merging of both HOCR files and elaborated images

At the creation of the repository an additional README.md file can be added for describing the document.

#### Repositories' functionalities
Repositories give the possibility to do some operation on them through some buttons displayed at the top of the home page:
 - `New file`, that lets the user to create new text files inside any folder
 - `Upload file`, that lets the user to add raw images in the `raw_data` folder to be elaborated
 - `Edit HOCR`, that allows to change the HOCR with an online editor (see [relative page](https://github.com/edoaxyz/documenti_aperti/wiki/Repositories'-functionalities:-HOCR-editor))
 - `Edit elaboration`, that allows to change the order that the system uses to elaborate the images and how it puts them in the PDF file (see [relative page](https://github.com/documenti-aperti/documenti_aperti/wiki/The-Edit-Elaboration-Page))
 - `Start elaboration`, that starts the elaboration with the given language, that can be chosen via the drop down menu, using the PySIC library (see relative page)

All these functionalities are managed by a main Python3 script that handles HTTPs requests made at specific URI according to the requested operation by buttons' forms through HTML.

### Issues
Internal and external users can use issues to report problems about a bad elaboration, in case the quality of the raw images is not enough to let the system to interprete the data correctly.
It's duty of the repository collaborators to resolve the issues.

### Pull requests
Users that aren't collaborators to a repository can help to resolve its issues by forking the main repository, working on the problems, and then doing a pull request to propose the changes to the collaborators of the repository. 
This way the collaborators can accept the help of the community by doing a simple merge.

### Releases
Releases are used, as the word says, to release a corrected and analyzed version of the document. A release will give as output the final PDF file contained in the `pdf_complete` folder, a ZIP file that contains the images inside the `images` folder and the HOCR file inside the `hocr` folder. Also, in the release page, the users that have edit access to repository will find a button named `Upload on Archive.org` which uploads the PDF file on [archive.org](https://archive.org) using S3 keys that can be provided in the user settings.

### Branches
Branches' functionalities hadn't been defined in the project and during the development, so every time an user works on a document, every modification has to be made in the master branch at the actual state of the project. But branches can have a possible implementation for defining a revision of a document. For example, if a document has 2 revisions, the latest one has to be in the master branch, and the other will be in another branch, defined as the older version.