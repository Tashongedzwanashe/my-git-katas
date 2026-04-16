## BASIC COMMITS

Concept: The Git Lifecycle (Untracked -> Staged -> Committed).

Command: git add <file> moves changes to the Staging Area.

Command: git commit -m "message" saves the snapshot permanently.

My Mistake: I thought once I git add a file, I can keep typing and then commit but I was Wrong. Git commits exactly what the file looked like at the moment you ran git add. If I change it again, I must add it again.

Recovery: Use git status constantly. It’s the "map" that tells you if you forgot to stage something.

## BASIC STAGING

Difference between Diffs
git diff: Shows what I changed but haven't staged yet (Red text).

git diff --staged: Shows what I have staged and am about to commit (Green text).

The "Undo" Buttons (Crucial!)
If I staged a file by mistake: git restore --staged <file> (Moves it from green back to red).

If I messed up the code and want to start over: git restore <file> (Wipes out local changes—be careful!).

A file can be "Staged" and "Modified" at the same time. Git commits the Staged version, not necessarily what is currently saved on the disk. Always run git status before committing to see what is actually "Going to be committed."

## Investigation (Git Objects)
 The "Under the Hood" Logic: Git doesn't save "changes"; it saves snapshots using three main objects:
    1. Commit: The "Wrapper." Contains the author, message, and a pointer to a Tree.
    2. Tree: The "Folder." Maps file names to Blob hashes.
    3. Blob: The "File Content." The actual data of your file (compressed).

 Forensic Commands:
     `git cat-file -p <hash>`: The "Swiss Army Knife." Pretty-prints ANY Git object.
     `git ls-tree master`: Shows the folder structure of the master branch at a glance.

If two files have the exact same content, Git only stores ONE blob. It just has two different names in the Tree pointing to the same hash. This makes Git incredibly efficient.

## BASIC BRANCHING
 The Teleport Command: `git switch <branchname>` is how I move.
 The "Magic" Workspace: When I switch branches, the actual files in my Kali folder change. 
     If I'm on `master`, I see `file2.txt`.
     If I'm on `mybranch`, `file2.txt` vanishes and `file1.txt` appears.
 Visualization is Key: `git log --oneline --graph --all` is the only way to see "where I am" versus "where the other branches are." Without the `--all` flag, I can't see the branches I'm not currently standing on.

Comparison Move
 Compare branches: `git diff mybranch master` 
     (Shows exactly what code is different between the two branches without having to switch back and forth).
     

## BASIC REVERT
 Concept: Reverting is the "Safe Undo." It doesn't delete the mistake; it adds a new commit that cancels it out. Use this for shared/public repositories.
 The Command: `git revert <commit-hash>`
 The "Security" Lesson: Reverting a file that contains passwords does not delete the password from history. 
     If I `revert` a secret, the file disappears from the current folder, but anyone can still find it by looking at the old commit using `git show`. 
     Pro-Tip: If you leak a real API key or password, `revert` isn't enough; you must rotate the key/password immediately!

Comparison: Revert vs. Reset
 `revert`: Makes a new commit (Safe for teams).
 `reset`: Deletes history (Dangerous for teams).
     
## BASIC STASHING
 Concept: Use `stash` when you aren't ready to commit but need to change branches or fix an urgent bug. It’s a "temporary storage" outside of your commit history.
 Essential Commands:
     `git stash`: Save all current changes (staged and unstaged).
     `git stash list`: See what's in the "drawer."
     `git stash apply --index`: The "Smart Restore." Brings back changes and remembers what you had already staged.
     `git stash drop`: Delete the stash after you're done with it.
     `git stash pop`: Apply + Drop in one command.

Recovery Note
If I accidentally run `git reset --hard` before committing, I lose everything unless I stashed it first. Stashing is a great "safety net" before trying risky commands.
     
## MERGE CONFLICTS
 The Conflict: Happens when two branches change the same line. Git stops and waits for me.
 The Recipe for Success:
    1. `git merge <branch>` -> See the "Conflict" error.
    2. Open the file and look for the `<<<<<<<` and `>>>>>>>` markers.
    3. Delete the markers and rewrite the text to keep the best of both.
    4. `git add <file>` -> This is how I tell Git "I fixed it!"
    5. `git commit` -> Finishes the merge.

Recovery
 If I get overwhelmed by a conflict and want to run away: `git merge --abort`. 
     (This resets everything back to before I tried to merge, like it never happened).     
     
     
     
