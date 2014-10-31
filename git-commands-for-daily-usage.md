### git commands for daily usage

<table><tr bgcolor="#FFFFFF"><th align="left">git clone </th><th>copy a git repository</th><th>

 <a target="new" href="http://git-scm.com/docs/git-clone">docs</a> &nbsp;</th><th>
      <a target="new" href="http://git-scm.com/book/en/Git-Basics-Getting-a-Git-Repository#Cloning-an-Existing-Repository">book</a></th></tr></table>
 

git clone https://github.com/moneymanagerex/moneymanagerex mmex

git submodule update --init

git reset --hard

git log --all --pretty=format:"%h %cd %s (%an)" --since='7 days ago'

##Branches
git checkout -b vomikan_dev

git checkout -b vomikan_dev origin/vomikan_dev

git checkout master

git branch -D vomikan_dev

git push origin --delete vomikan_dev

