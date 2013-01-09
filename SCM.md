## Import repository without Eclipse project

''Team -> Share Project... -> Git -> Use or create repository in parent folder or project -> .git``

## Show each line author

``git blame``

http://wiki.eclipse.org/EGit/User_Guide#Finding_the_author_of_each_line_in_a_file

Selecting the Team > Show Annotations action on file selections will open the editor and display an annotation ruler with commit and author information for each line in a file. Hovering over the ruler will display a pop-up showing the commit id, author, committer, and the commit message.

The look and feel of the blame annotation editor ruler can be configured from the Revisions sub-menu available from the ruler context-menu. 

## Mercurial

Search revs with keyword

``hg log -k '#13238 ' | perl -nle '/^changeset:\s*(.*)/ && print $1'``

## GIT

Create patch from single commit

``git format-patch -1 7adbbcec773d555f9aedd93ccdd1eef3b96a8186 --stdout``

Show local changes

``git diff HEAD``

Show last changes

``git diff HEAD^``

Cancel local changes

``git checkout .``