The front-end part of the project is composed by a fork of the original [Gitea](https://github.com/go-gitea/gitea) project, modified for the request that we had, or rather, to create a web platform able to give to users the ability to upload images that contain text, and convert them in a readable PDF file. 

## Using Gitea functionalities
As you know [Gitea](https://github.com/go-gitea/gitea) offers an alternative for GitHub and other popular code hosting services, so it implements the same structure as they does. In fact it has repositories, issues, pull requests, branches, forks, mirrors... and more. We tried to redesign the use of those functionality according to our requirements.

### Repositories
We intended every repository as a document, so every time we refer to a document we are speaking about a repository. 
If a document is composed by more chapters the user should create as many repositories as the number of chapters of the document, adding the suffix "chapter_x" where x is the number of the chapter starting by zero. (zero should be used only if the document has an introduction, a biography etc etc)

#### The structure of repositories
So, first of all, we needed to define a structure for every document (identified as a repository), so that every repository is made of 4 folders:
 - raw_data, used for putting in it the raw images of a document
 - images, which contains the elaborated images
 - hocr, which contains the HOCR files created by elaboration 
 - pdf_complete, which contains a PDF file created by the merging of both HOCR files and elaborated images

At the creation of the repository an additional README.md file can be added for describing the document.

#### Repositories' functionalities
Repositories give the possibility to do some operation on them through some buttons displayed at the top of the home page:
 - New file, that lets the user create new text files inside any folder
 - Upload file, that lets the user add raw images in the raw_data folder to be elaborated
 - Edit HOCR, that allows to change the HOCR with an online editor (see relative page)
 - Edit elaboration, that allows to change the order that the system uses to elaborate images and put them correctly in the PDF file (see relative page)
 - Start elaboration, that starts the elaboration with the given language, that can be chosen via the drop down menu, using the PySIC library (see relative page)

All these functionalities are managed by a main Python3 script that handles HTTPs requests made at specific URI according to the requested operation by buttons' forms through HTML.

### Issues
Users, also external ones, can use issues for reporting problems about a bad elaboration, in fact when raw images are taken in bad condition system cannot handle it well, so it could leave some strange words in the HOCR file, that can be reported by users using issues.

### Pull requests
If users want to edit HOCR files themselves without waiting for the owner of the repository to apply the changes, the user can fork the main repository, edit the forked HOCR file using the online HOCR editor, and then make a pull request without letting the owner change it. Anyway, the owner, or one of the collaborators, needs to approve and merge in the master branch the pull request.

### Releases
Releases are used, as the word say, for releasing a corrected and analyzed version of the document. A release will give

### Branches
Branches' functionalities hasn't been defined in the first project and in development, so every time an user works on a document, every modification must be in the master branch at the actual state of the project. But branches can have a possible implementation for defining a revision of a document, leaving the master branch to the latest revision, so, for example, if a document has 2 revisions, the latest one will be in master branch, and the other will be in another branch named as the name of the revision.
