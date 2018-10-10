_**Note: This style guide was [originally written](https://github.com/JoinColony/colonyBeta/wiki/Git-Style-Guide) by [Thiago](https://github.com/thiagodelgado111) for the colonyBeta repository.**_

A simple style guide to helps us use the same standards, 
Please feel free to contribute and add more tips to it 😎 💅 💪 


### Branches

- Try to keep names as short as possible
- Use one of these keywords to describe what you're doing on that branch:
  [feature, bug, maintenance or experiment]
- Use this naming pattern, no spaces, separating words using hyphens:
  `<feature | fix | maintenance | experiment | ui> / <issue no.>-branch-name-with-hyphens`
- If you're working with a colleague on the same branch, **never**, **ever**, push with force without a `git pull --rebase` first
- Consider merging commits that could be merged into a single one without mangling different things together. e.g: styling and performance fix
- Keep your branches small. Reviewing a branch when you keep forgetting what was the first commit you looked at doesn't help
- If to use the force you need, instead of `git push --force` please use `git push --force-with-lease` instead
- Delete your branches after merging a PR

_Tip: Use `--squash` and `--fixup` to help later when you're rebasing, don't forget the `--autosquash` flag._

### Commit messages

- The 50/72 rule. The first line should be capitalized and can go up to 50 chars, following lines should preferably be wrapped at 72
- Bullet points are good, please use indentation though. For the bullet, you can choose between asterisks or hyphens
- For the first line, try to be specific. e.g: "Start IPFS on --offline mode" instead of "Fix a bug with IPFS setup"
- If you're adding or changing existing tests, they should go on the same commit
- Be kind to your reviewers. Make small, self-contained, consistent commits and they will love you 😍

_Tip: Use `git add -p` to interactively pick what do you wanna add to your commit._

Example:
```
It should always be capitalized, 50 chars or less

Here goes the description, a more detailed version of the first line.
It should always wrap to 72 chars or less. This is a good practice and
a known standard.

Still on the first line, try to use imperative e.g: "Fix IPFS bug"
instead of "Fixes an IPFS bug" – it should be more specific than
"fixes a bug" as well.

You can add more paragraphs, just put another blank line to separate
them from others. 🚀

- Bullet points are nice  but we need a blank line to separate them from
  the description. They should follow indentation rules, like this one.

- Using a hyphen for the bullet
```

### Rebasing

- We always use rebase instead of merge. So when the base branch gets updated, pull the changes or rebase directly from upstream.
  e.g: `git rebase origin/develop`
- Solve rebase issues or conflicts carefully, if you're not sure you're doing the right thing. `git rebase --abort` and ask one of your
  peers to help with that – the author of that change preferably.


### Misc
- Use `git diff --name-only origin/develop -- src/client/**/*.css` to get the names of the changed file
- `git reflog` save lives, use it with care

**Links**

- https://developer.atlassian.com/blog/2015/04/force-with-lease/
- http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html