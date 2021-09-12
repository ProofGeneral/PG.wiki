## Guidelines to fetch and test a Pull Request (say, PR #200) locally

* install the [`git-pr`](https://github.com/erikmd/git-scripts/#git-pr) and [`git-prw`](https://github.com/erikmd/git-scripts/#git-prw) extra Git commands;
* `cd` in the `PG` repository (in the sequel, we assume the remote `origin` is bound to URL `git@github.com:ProofGeneral/PG.git`);
* run **`git pr 200 origin`** to fetch a *read-only branch* for PR #200 (or **`git prw 200 origin -f`** to get a *read-and-write branch*).

## Checklist before merging a PR

* The `CHANGES` file must be updated, at least for new features and user-facing enhancements.
* The CI checks must be green (otherwise in the case of a "spurious failure", you may want to append an excerpt of the failing log in [issue #537](https://github.com/ProofGeneral/PG/issues/537)).
* Each non-trivial PR should have been tested by one maintainer (see the [Guidelines](#guidelines-to-fetch-and-test-a-pull-request-say-pr-200-locally) above)
* Ideally, the standard Elisp conventions (recommended by [MELPA](https://github.com/melpa/melpa/blob/master/CONTRIBUTING.org#making-your-package-ready-for-inclusion) maintainers: [Emacs Lisp conventions](https://www.gnu.org/software/emacs/manual/html_node/elisp/Tips.html) & [Emacs Lisp Style Guide](https://github.com/bbatsov/emacs-lisp-style-guide)) should be followed for the added code.

  In particular, the following remark (taken from the [Emacs Lisp coding conventions](https://www.gnu.org/software/emacs/manual/html_node/elisp/Coding-Conventions.html)) is paramount:

  > You should choose a short word to distinguish your program from other Lisp programs. The names of all global symbols in your program, that is the names of variables, constants, and functions, should begin with that chosen prefix. Separate the prefix from the rest of the name with a hyphen, `-`.
  >
  > This practice helps avoid name conflicts, since all global variables in Emacs Lisp share the same name space, and all functions share another name space.
  >
  > Use two hyphens to separate prefix and name if the symbol is not meant to be used by other packages. 

## Merging a PR

There are 3 PR merging strategies in GitHub (`Merge`, `Merge/Squash`, `Merge/Rebase`).

But for merging PRs, we should rather use `Merge` or `Merge/Squash`:

* `Merge` is always a good, standard choice;

* `Merge/Squash` is especially fine if we don't want to keep the commit history of the PR branch **or if the PR already contains only one commit**;

* whereas **`Merge/Rebase` has two drawbacks**:
  1. there is no mention anywhere of the PR number in the generated commits messages;
  2. and the resulting commits are not GPG-signed (cf. the missing `Verified` badge on those commits).
  
  *actually `Merge/Rebase` might be handy only in the case of "nested PR merging" (namely: we would `Merge/Rebase` an intermediate PR into a feature branch (for which the intermediate PR number would be useless), then create a subsequent PR, and finally `Merge` it from the feature branch to the `master` branch istelf)*.