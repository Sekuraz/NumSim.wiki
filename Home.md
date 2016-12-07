cd /where/ever/your/code/is

# First method will only work with the ssh config snippet
git clone git@simsgs.informatik.uni-stuttgart.de:SGpp/SGpp.git
# Alternatively: clone via https:
#git clone https://simsgs.informatik.uni-stuttgart.de:8444/SGpp/SGpp.git

cd SGpp

git config alias.sup "log --all --graph --pretty=format:'%Cblue%h%C(yellow)%d %Creset%s %Cgreen(%cr) %Cred%an%+b'"
git config alias.amend "commit --amend -c HEAD --reset-author"
git config alias.co "checkout"
git config branch.autosetuprebase always
git config branch.master.rebase true 

git config push.default current
git config color.ui auto

#TODO, if not using vim or ide
git config core.editor vim #watever you want to have, emacs, gedit,...
git config diff.tool vimdiff #possible values: kdiff3, tkdiff, meld, xxdiff, emerge, vimdiff, gvimdiff, ecmerge, and opendiff
git config merge.tool vimdiff #possible values: kdiff3, tkdiff, meld, xxdiff, emerge, vimdiff, gvimdiff, ecmerge, and opendiff