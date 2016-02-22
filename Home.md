<h1>Welcome to the Emacs-helm wiki!</h1>

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-generate-toc again -->
**Table of Contents**

- [Helm wiki maintainer instructions](#helm-wiki-maintainer-instructions)
- [Install](#install)
- [Emacs completion vs Helm](#emacs-completion-vs-helm)
    - [Emacs default completion is **minibuffer centric**](#emacs-default-completion-is-minibuffer-centric)
    - [Helm is **completion window centric**](#helm-is-completion-window-centric)
    - [The key implications of the helm "mental model"](#the-key-implications-of-the-helm-mental-model)
- [General helm commands](#general-helm-commands)
    - [Yanking text](#yanking-text)
- [Overview of preconfigured helm commands](#overview-of-preconfigured-helm-commands)
- [Special commands](#special-commands)
- [Other tools](#other-tools)
- [Helm mode](#helm-mode)
    - [Customize how helm-mode behave](#customize-how-helm-mode-behave)
        - [Use helm-mode and ido-mode](#use-helm-mode-and-ido-mode)
- [Usefuls extensions](#usefuls-extensions)
- [Interaction of helm with other emacs extensions](#interaction-of-helm-with-other-emacs-extensions)
    - [linum-relative](#linum-relative)
- [The Helm workflow with files, directories and buffers](#the-helm-workflow-with-files-directories-and-buffers)
- [Usefuls links](#usefuls-links)

<!-- markdown-toc end -->


# Helm wiki maintainer instructions

1. Checkout wiki repo at https://github.com/emacs-helm/helm.wiki.git
2. Get markdown-toc package
3. Edit wiki.
4. Run M-x `markdown-toc-generate-toc` inside its section

# Install

First get the files from the git repo:

The Helm git repo is at:
 <https://github.com/emacs-helm/helm>
 There, you will find tarballs of differents versions in the `Tags` section.

To get it with git:

    git clone https://github.com/emacs-helm/helm

After helm directory is downloaded by git, cd into it and run `make`.
Edit your `init.el` file and add:

```emacs-lisp
(add-to-list 'load-path "/path/to/helm/directory")
(require 'helm-config)
```

For a quick tryout, use the shell script provided with helm. Run it in shell: 

    ./emacs-helm.sh

WARNING: When helm is installed using custom autoloads or with a personal configurations, debug them properly to avoid random failures.

# Emacs completion vs Helm

The default minibuffer completion in Emacs changes in subtle ways in Helm that trip new Helm users
([1][mental1], [2][mental2], [3][mental3]). 

## Emacs default completion is **minibuffer centric**

`<tab>` in Emacs narrows selections in the minibuffer. Typing more keys followed by `<tab>` keeps narrowing the selections in the minibuffer. At anytime, hitting `<enter>` selects the item from the minibuffer. All the interactivity happens in the **minibuffer**.

## Helm is **completion window centric**

In Helm, all the interactivity happens in the completion window (and not the minibuffer). More specifically on the currently highlighted item in the completion window. 

Typing new keystrokes narrows the **completion window**. Finish typing until the desired item is highlighted. Or navigate to it using `<C-n>`.  At anytime, hitting `<enter>` selects the item from the **completion window**.

## The main change when using helm way of completion

1. `<tab>` is unneeded

    - Narrowing and selecting does not use the minibuffer. No point transforming it like the regular Emacs completion.

2. `<tab>` in Helm is used for alternate **actions**. 

    - Helm offers multiple actions for completion through `<tab>`. This is a primary feature of Helm completion process.     
    - Helm does not do expansions with `<tab>`. 

# General helm commands

Helm depends on knowing just a few key bindings, which are auto documented in the mode-line. Where appropriate, more bindings are displayed in Helm buffer's header.

-   To list available actions 

        TAB

-   To invoke persistent action

        C-z

-   To mark a candidate

        M-<SPACE>

For other key bindings not shown in the mode-line, 

        C-h m

## Yanking text

Yank symbol at point from `helm-current-buffer` (i.e. buffer where a helm command was invoked) and copy it to the minibuffer:

        M-n

To append next word at point from `helm-current-buffer` to the minibuffer:

        C-w

# Preconfigured helm commands

 Helm comes preconfigured with a Helm menu. Key bindings for these commands are prefixed with `helm-command-prefix-key` (default is `C-x c`).

The menu item `helm all commands` is another way to discover Helm commands. It runs (helm-execute-helm-command). Another way is to run helm-M-x (`helm-command-prefix-key` `M-x`) and type helm.

To invoke a helm version of a command, run `helm-command-prefix-key` first. `helm-M-x` for `M-x` for example. To replace the key bindings with helm version, set it in the init.el as follows:

    (global-set-key (kbd "M-x") 'helm-M-x)

# Special command

`C-h m` shows Helm commands.

# Other tools

`M-x` `helm-` to browse other powerful tools that come with helm: 

# Helm mode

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

# Other Useful extensions

MELPA and other repositories have many useful extensions, some of which are redundant as `helm` already provides them now. Review if they already exist as part of the default `helm-mode` before downloading new extensions. 

# Interaction of helm with other emacs extensions

## linum-relative

`(helm-linum-relative-mode 1)` enables linum-relative in helm. Helm buffers then display nine numbered candidates before an  after the current selection (highlighted line). `C-x <n>` jumps to before, and `C-c <n>` jumps to after the highlighted line.

# The Helm workflow for files, directories and buffers

New Helm workflow uses fewer buffers. Whereas the old workflow opened many dired buffers stacked in the workspace, the new approach uses virtual dired buffers without cluttering the buffer list with many dired buffers.  The decluttering of buffers also helps with running `helm-locate` without conflicts; there's also less need to resort to other workarounds, such as running `helm-multi-files`. 

The new approach uses `helm-find-files` as the starting point, never opens dired buffers yet provides easy access to common helm commands, such as grep, locate, find, etc. These helm commands, moreover, are not limited to current directory because helm now allows marking files in other directories before running the commands. 

Other quick jumping off features of `helm-find-files`:


`C-x C-d` (`helm-browse-project`) shows buffers and files in the project

`C-c C-d` with prefix argument shows files in this directory and its subdirectories recursively

When using [helm-ls-git](https://github.com/emacs-helm/helm-ls-git) and [helm-ls-hg](https://github.com/emacs-helm/helm-ls-hg), files under version control have a corresponding backend indicator.

`C-x C-b` to switch back to the resumed helm sources 

`M-p` to access history of directories access by `helm-find-files`

`C-c h` to access the full history of files (`file-name-history`)

`C-x C-f` switches back to `helm-find-files`

# Usefuls links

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