# Git & Team Workflow interview questions

pubspec.lock and pubspec.yaml merges, FVM SDK pinning, ARB and generated Dart files, release hotfixes, reflog and bisect, pub workspaces. Junior · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/flutter-git-workflow/)** · [All Flutter topics](../README.md#all-topics)

### 1. QA reports a crash in the Play build `2.3.0+41`, so you run `git checkout v2.3.0` and commit a fix. What are a commit, a branch and `HEAD`, and where did the fix go?

A commit is a saved snapshot of the project that points to its parent, a branch is a movable name for one commit, and `HEAD` marks what you have checked out. After `git checkout v2.3.0` it holds a bare commit hash, a **detached HEAD**, so your fix belongs to no branch.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/qa-reports-a-crash-in-the-play-build-2-3-0-41-so-you-run-git-checkout-v2-3-0/)

### 2. A teammate merged a PR that upgraded `go_router` in `pubspec.lock`. What do `git fetch` and `git pull` each do to your checkout, and what do you run after pulling?

`git fetch` only downloads new commits and moves `origin/main`, leaving your branch and files alone, while **`git pull`** fetches and then merges or rebases those commits into the branch you are on. After the pull, install the new lock with `flutter pub get`.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75802)

### 3. Your `feature/onboarding` branch is behind `main`, which has moved to a newer Flutter in `.fvmrc`. Do you merge `main` in or rebase, and when is rebasing off-limits?

Both bring in `main`'s work: a merge adds one merge commit and leaves your commits untouched, while a **rebase** replays your commits on top of `main` as new commits with new hashes. Rebase only a branch nobody else has pulled.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/your-feature-onboarding-branch-is-behind-main-which-has-moved-to-a-newer/)

### 4. Two branches added strings to `lib/l10n/app_en.arb` and the merge conflicts there. How do you resolve it, and what happens to the generated localization classes?

Keep both sides' keys in the **ARB file**, fix the JSON commas and delete the markers, then rebuild the Dart classes with `flutter gen-l10n` instead of merging generated code by hand.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/two-branches-added-strings-to-lib-l10n-app-en-arb-and-the-merge-conflicts-there/)

### 5. Mid-way through a widget change, release 2.3 needs a crash fix that is already on `main`. How do `git stash` and `git cherry-pick` get you there, and what can go wrong?

`git stash -u` shelves your unfinished edits so you can switch branches, **`git cherry-pick`** copies the fix commit from `main` onto `release/2.3` as a new commit, and `git stash pop` brings your work back afterwards.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75805)

### 6. Which files of a Flutter project stay out of git, and why does `android/local.properties` still show as modified after you added it to `.gitignore`?

**`.gitignore`** only stops untracked files from being added, so a file Git already tracks stays tracked; `git rm --cached android/local.properties` plus a commit removes it from the repository and keeps it on your disk.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75806)

### 7. How do you make every laptop and the CI build with the same Flutter SDK, and which FVM files go into git?

Pin the version with `fvm use 3.38.0`, which writes **`.fvmrc`**, and commit that file: developers run `fvm install`, CI reads the same file, and the SDK itself never enters the repository.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75807)

### 8. After `git merge main`, both `pubspec.yaml` and `pubspec.lock` conflict. How do you resolve them without hand-editing the lock file?

Merge `pubspec.yaml` by hand, keeping both sides' dependencies, then take `main`'s **`pubspec.lock`** and run `flutter pub get`: pub keeps every version `main` locked and resolves only what your branch added.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75808)

### 9. Starting each time from the pushed history below, where does the version bump in `pubspec.yaml` end up after each command, and which one is safe on `main`?

```shell
# main, already pushed; the working tree is clean
#   f7 Bump version to 2.4.0+57   <- HEAD (changed pubspec.yaml)
#   e6 Add promo banner
#   d5 Init

git reset --soft HEAD~1     # A
git reset --mixed HEAD~1    # B
git reset --hard HEAD~1     # C
git revert HEAD             # D
```

A, B and C all move `main` back to `e6` and differ only in where the bump goes: staged, unstaged or deleted. Only **`git revert`** (D) undoes it with a new commit and rewrites nothing, so it is the one for a pushed branch.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75809)

### 10. Your branch has commits like "regenerate freezed", "fix analyzer" and "wip". How do you tidy it with an interactive rebase, and why push with `--force-with-lease`?

Run `git rebase -i origin/main` and turn the noise into `fixup` lines under the commits they belong to, so each model change ships with its regenerated `*.freezed.dart`. The rewritten branch needs a force push, and **`--force-with-lease`** refuses it if someone pushed meanwhile.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75810)

### 11. You ran `git reset --hard` to throw away broken `build_runner` output, and two commits of widget work vanished with it. How do you get them back?

A reset only moves the branch label, so the commits still exist: **`git reflog`** lists every position `HEAD` has had, and `git reset --hard HEAD@{1}` or `git branch rescue <sha>` puts a name back on the state from before the reset.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75811)

### 12. A golden test for `ProductCard` started failing somewhere in the last 60 commits. How do you find the commit that broke it with `git bisect run`?

Mark the current commit bad and the last good release tag good, then **`git bisect run`** checks out the midpoint, runs the golden test and halves the range by its exit code until one commit is left, about six steps for 60 commits.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75812)

### 13. How should commit messages look in a Flutter app repository, and how can Conventional Commits drive the `version:` line in `pubspec.yaml`?

A short imperative subject says what changed and the body says why; with **Conventional Commits** (`feat:`, `fix:`, `feat!:`) a tool such as release-please computes the next version and the changelog straight from that history.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75813)

### 14. Your pull request changes 300 lines of Dart and 2,500 lines of `*.g.dart` and `*.freezed.dart`. How do you make it easy to review?

Mark generated files as **`linguist-generated`** in `.gitattributes` so GitHub collapses them, keep the hand-written part small, and say in the description what to look at and how you tested it on both platforms.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75814)

### 15. Your app redesign branch has lived for a month and now conflicts with half of `main`. How do you land it, and how do you avoid this next time?

Merge `main` into the branch once, resolve and test on both platforms, then land the work in slices; next time build the redesign on `main` from day one behind a **feature flag**.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75815)

### 16. You pushed `config/prod.json`, read by `--dart-define-from-file`, with a Stripe secret key in it. What do you do, and why is a commit deleting it not enough?

**Rotate the key first**: roll it in the Stripe dashboard, because the old value stays in every earlier commit, clone and fork, and a delete commit only hides it from the latest version. Then rewrite history with `git filter-repo` and force-push.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75816)

### 17. PR #73 added a dark theme and was reverted on `main` after it broke the splash screen. The fixed branch was merged again, yet `main` still has no dark theme. Why?

```shell
git switch main
git merge --no-ff feature/dark-theme    # PR #73: ThemeData.dark and a settings toggle
git revert -m 1 HEAD                    # splash screen broke: undo the merge
git push

git switch feature/dark-theme
git commit -am "fix: read brightness after the splash route"
git switch main
git merge feature/dark-theme            # merges cleanly, one file changed
```

The **revert** removed the dark theme's changes but not its commits, which are still part of `main`, so the second merge brings only what is new on the branch since then: the one-line splash fix.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75817)

### 18. Three Flutter apps share a design system and an API client. When do you keep them in one repository with a pub workspace, and when in separate repositories?

Keep them in one repository with a **pub workspace** when apps and packages change together: a breaking change in the API client and its fix in all three apps then land in one pull request. Separate repositories suit packages with their own owners and release cycle.

[Full answer →](https://irbisa.com/topic/flutter-git-workflow/#q-75818)
