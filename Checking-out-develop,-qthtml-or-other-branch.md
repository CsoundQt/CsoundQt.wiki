Since version 0.9.2 the latest stable release is kept in ***master*** branch in Github repository, the newest modifications and fixes in ***develop*** branch. Experimental features may be developed also in other branches. For building yourself, it makes mostly more sence to check out *develop* branch. 

You need [git](https://git-scm.com/) software. To clone the github repository in your computer:
    
    $  git clone https://github.com/CsoundQt/CsoundQt.git 
    
Then fetch the develop branch (first time you use it):

    $ git checkout -b develop origin/develop
    
To change between the branches use command *git checkout <branchname \>*

    $ git checkout develop # or: git checkout master 

If you want to check out to some other branch, just replace the 'develop' in the examples with the branch name. For example


    $ git checkout -b develop origin/qthtml

OR:

**if you use QtCreator**, go to *Tools -> Git -> Local reposityory -> Branches*. (it is wise to do *Git -> Remote repository -> Pull* first and update to the newest state).

Under *Remote branches* you see `develop` and other branches. Select the branch you are intrested in and and click *"Checkout"*.

Answer "Yes" to "Would you like to create local branch?"

Then enter "develop" as the name of the local branch (or use another name if you feel like) and press "OK".

After that you can change between the branches selecting the one from *Local branches* you want to be in and click *"Checkout"*.






