<h1>Welcome to the Emacs-helm wiki!</h1>

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Table of Contents**

- [Helm wiki maintainer instructions](#helm-wiki-maintainer-instructions)
- [Install](#install)
    - [From source code](#from-source-code)
        - [Dependencies](#dependencies)
    - [From MELPA](#from-melpa)
- [Helm completion vs Emacs completion](#helm-completion-vs-emacs-completion)
    - [Helm interaction model](#helm-interaction-model)
- [General helm commands](#general-helm-commands)
    - [Yanking text](#yanking-text)
- [Preconfigured helm commands](#preconfigured-helm-commands)
- [Show helm commands](#show-helm-commands)
- [Browse other tools](#browse-other-tools)
- [helm-mode](#helm-mode)
    - [Customize helm-mode](#customize-helm-mode)
        - [Use helm-mode and ido-mode](#use-helm-mode-and-ido-mode)
- [Other useful extensions](#other-useful-extensions)
- [Helm with other emacs extensions](#helm-with-other-emacs-extensions)
    - [linum-relative](#linum-relative)
- [Helm workflow for files, directories and buffers](#helm-workflow-for-files-directories-and-buffers)
- [Useful links](#useful-links)

<!-- markdown-toc end -->


# Helm wiki maintainer instructions

1. Checkout wiki repo at https://github.com/emacs-helm/helm.wiki.git
2. Get markdown-toc package
3. Edit wiki.
4. Run M-x `markdown-toc-generate-toc` inside its section

# Install

## From source code

### Dependencies

Only [popup](https://github.com/auto-complete/popup-el) is needed, but
you should also install [async](https://github.com/jwiegley/emacs-async)
which will allow you to copy/rename etc... asynchronously from helm.
Note that async is mandatory when installing from MELPA see below installation from MELPA.

First get the files from the git repo:

The Helm git repo is at:
 <https://github.com/emacs-helm/helm>
See the `Tags` section for tarballs for different versions. 

To get the files with git:

    git clone https://github.com/emacs-helm/helm

After helm directory is downloaded by git, cd into it and run `make`.
Edit your `init.el` file and add:

```emacs-lisp
(add-to-list 'load-path "/path/to/helm/directory")
(require 'helm-config)
```


For a quick tryout, use the shell script provided with helm. Run it in shell from your helm directory: 

    ./emacs-helm.sh

_Note:_ You can create a symlink of `emacs-helm.sh`.
When reporting a bug always verify if helm works as expected from  `emacs-helm.sh`.

_WARNING:_ When helm is installed using custom autoloads or with a personal configurations, debug them properly to avoid random failures.

## From MELPA

Helm can also be installed from MELPA repository at http://melpa.org/. No further configuration is necessary to run helm other than perhaps a one-line entry in the Emacs init file:

(require 'helm-config)

_WARNING:_ Helm upgrades from MELPA repository encountered errors because of the way package.el fetched and compiled updates for existing packages. To get around these errors, Helm adds Async as a dependency package install. Async forces compilation in a clean environment, which solves those compilation errors. Since async has other benefits as well, both for Helm and other packages, we recommend installing async even for Helm installs using git. See FAQ for details.

_Note:_ Always restart Emacs for Helm updates from MELPA repositories to take effect.

For a quick tryout, use the shell script provided with helm. Run it in shell from your helm directory: 

    ./emacs-helm.sh

_Note:_ You can create a symlink of `emacs-helm.sh`.
When reporting a bug always verify if helm works as expected from  `emacs-helm.sh`.


_Note to Linux Distributions Maintainers_

Only the extensions in the github emacs-helm repository are supported.

# Helm completion vs Emacs completion

Helm completion changes the default minibuffer completion in Emacs. Since this change is subtle in key bindings yet novel in visual feedback, new Helm users have been tripped ([1][mental1], [2][mental2], [3][mental3]). 

Why the change? Because Emacs default completion is **minibuffer centric**, whereas Helm is **completion-window centric**. 

In Emacs default, `<tab>` narrows selections in the **minibuffer**. Typing more keys followed by `<tab>` keeps narrowing the selections in the minibuffer. At anytime, hitting `<enter>` selects the item from the minibuffer. All the interactivity happens in the **minibuffer**.

In Helm, on the other-hand, all the interactivity happens in the **completion window** (and **not** in the minibuffer). The action takes place at currently highlighted item in the completion window.  Typing new keystrokes narrows the **completion window**. Finish typing until the desired item is highlighted or navigate to it using `<C-n>`. Hitting `<enter>` at anytime selects the highlighted item from the **completion window**.

## Helm interaction model

Helm's interactivity makes the `<tab>` key redundant for expansions because the selection candidates are already made visible in the Helm completion window by default. So, 

1. `<tab>` is unneeded. Moreover, narrowing and selecting do not use the minibuffer area; no point transforming minibuffer with completion candidates.

2. `<tab>` in Helm is therefore used for alternate **actions**. Since this feature is essential part of Helm completion process, Helm therefore does not do expansions with `<tab>`. 

Because the `<tab>` key is so ingrained in the muscle memory of long-time Emacs users, transition to Helm's interactivity will require a conscious visual adjustment (to look in the completion window), and a conscious mental adjustment to ignore `<tab>` key when completing and go straight to `<RET>` key. Helm's approach to completion on the whole takes fewer keystrokes, provides better visual cues, yet completes quicker.

# General helm commands

Helm's functionality needs only a few general key bindings as shown below. These are also auto documented in the mode-line. 

`TAB` lists available actions  

`C-z` invokes the persistent action

`M-<SPACE>` marks a candidate

`C-h m` shows other key bindings besides those shown in the modeline 

Also look in the Helm buffer's header for any other active key bindings.

## Yanking text

Yank symbol at point from `helm-current-buffer` (i.e. buffer where a helm command was invoked):

`M-n` copies yanked symbol to minibuffer

`C-w` appends word next to point to the minibuffer

# Preconfigured helm commands

`helm-command-prefix-key` is the prefix for the preconfigured helm menu

`C-x c` is the default key binding for `helm-command-prefix-key`

`helm-M-x` and then type `helm` to discover helm commands. This is the same as running (`helm-command-prefix-key` `M-x`).

`helm all commands` menu item is another way to discover helm commands. It runs `(helm-execute-helm-command)`. 

`helm-command-prefix-key` followed by any regular emacs key invokes the helm version of the same command. For example, `helm-M-x` for `M-x`.

To run the helm version of a command with a key binding, set it in the init.el as follows:

    (global-set-key (kbd "M-x") 'helm-M-x)

# Show helm commands

`C-h m` shows helm commands and currently active key bindings

# Browse other tools

`M-x` `helm-` to browse other installed helm tools. 

# helm-mode

`helm-mode` enables helm completion globally for any Emacs command using `completing-read` or `read-file-name`.

`helm-mode` completes with `completion-at-point` and implements `completion-in-region-function` for `completing-read-multiple` for Emacs 24.4 and later versions.

Helm provides generic functions for completions to replace TAB completion in Emacs with no loss of functionality. To use Helm's generic functions, first set them in init.el as follows:

    (global-set-key (kbd "M-x")                          'undefined)
    (global-set-key (kbd "M-x")                          'helm-M-x)
    (global-set-key (kbd "C-x r b")                      'helm-filtered-bookmarks)
    (global-set-key (kbd "C-x C-f")                      'helm-find-files)

Then enable in the `init.el` with:

    (helm-mode 1)

Or enable interactively with: 

    M-x helm-mode

## Customize helm-mode

To customize completion interface or disable completion for specific commands in `helm-mode`, edit `helm-completing-read-handlers-alist`. See C-h v `helm-completing-read-handlers-alist` for details.

### Use helm-mode and ido-mode

To use `ido` for some commands and `helm` for others, then do not enable `ido-mode`. Instead customize `helm-completing-read-handlers-alist` to specify which command uses `ido`. 

Say for example, we want `find-file-read-only` to use `ido` and  `find-file` to use `helm`, then 
1) In your emacs init file, turn on `helm-mode`.
2) In customize-group `helm-mode` add a key to `helm-completing-read-handlers-alist` for `find-file-read-only` with `ido` value. In elisp, it is: 

     (find-file-read-only . ido)

With `helm-mode` active, to specify emacs default completion instead of either `ido` or `helm`, then use nil for the key value: 

     (find-alternate-file . nil)

# Other useful extensions

MELPA and other repositories have many useful extensions, some of which are redundant as `helm` already provides them now. Review if they already exist as part of the default `helm-mode` before downloading new extensions. 

# Helm with other emacs extensions

## linum-relative

`(helm-linum-relative-mode 1)` enables linum-relative in helm. Helm buffers then display nine numbered candidates before an  after the current selection (highlighted line). `C-x <n>` jumps to before, and `C-c <n>` jumps to after the highlighted line.

# Helm workflow for files, directories and buffers

New Helm workflow uses fewer buffers. Whereas the old workflow opened many dired buffers stacked in the workspace, the new approach uses virtual dired buffers without cluttering the buffer list with many dired buffers.  The decluttering of buffers also helps with running `helm-locate` without conflicts; there's also less need to resort to other workarounds, such as running `helm-multi-files`. 

The new approach uses `helm-find-files` as the starting point, never opens dired buffers yet provides easy access to common helm commands, such as grep, locate, find, etc. These helm commands, moreover, are not limited to current directory because helm now allows marking files in other directories before running the commands. 

Other quick jumping off features of `helm-find-files`:


`C-x C-d` (`helm-browse-project`) shows buffers and files in the project

`C-c C-d` with prefix argument shows files in this directory and its subdirectories recursively

When using [helm-ls-git](https://github.com/emacs-helm/helm-ls-git) and [helm-ls-hg](https://github.com/emacs-helm/helm-ls-hg), files under version control have a corresponding backend indicator.

`C-x C-b` to switch back to the resumed helm sources 

`M-p` to access history of `helm-find-files`

`C-c h` to access the full history of files (`file-name-history`)

`C-x C-f` switches back to `helm-find-files`

# Useful links

Helm on Github.
  <https://github.com/emacs-helm/helm>
 
A tutorial showing Helm's versatility (by helm user, Tuhdo):
  <http://tuhdo.github.io/helm-intro.html>

Subscribe to helm mailing-list: 
 <https://groups.google.com/group/emacs-helm?hl=en>

Helm on gmane: [gmane.emacs.helm.user](http://dir.gmane.org/gmane.emacs.helm.user)

!REF

[1]: https://github.com/emacs-helm/helm/blob/master/doc/Home.mdpp
[2]: https://github.com/thierryvolpiatto/markdown-pp#readme
[mental1]: https://github.com/emacs-helm/helm/issues/495
[mental2]: https://github.com/emacs-helm/helm/issues/222
[mental3]: https://groups.google.com/forum/#!topic/emacs-helm/zaBbg2tFAuM
