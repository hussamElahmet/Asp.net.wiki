Error encountered while pushing branch to the remote repository: rejected Updates were rejected because the tip of your current branch is behind its remote counterpart. Integrate the remote changes  before pushing again.
Failed to push the branch to the remote repository. See the Output window for more details.
Pushing feature/evr-eld-he-bugfix
To http://eld-tfs/DefaultCollection/LYBS_IV/_git/LYBS_IV
failed to push some refs to 'http://eld-tfs/DefaultCollection/LYBS_IV/_git/LYBS_IV'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

*****************************************************************************


Answer : add -f befor pushing 
 git push -f origin  develop-eld feature/evr-eld-he-bugfix
