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

`helm-mode` behavior can be customized as follows:

To disable completion or change the completion interface for a specific command, customize `helm-completing-read-handlers-alist`. See C-h v `helm-completing-read-handlers-alist` for details.

### Use helm-mode and ido-mode

If you like ido for some commands and helm for other commands, you should not enable `ido-mode`,
instead customize `helm-completing-read-handlers-alist`; For example, you want `ido-mode`
for `find-file-read-only` and `helm-mode` for `find-file`:
1) In your config you turn on `helm-mode`.
2) In customize-group `helm-mode` add to `helm-completing-read-handlers-alist`
`find-file-read-only` as key and `ido` as value.
In elisp it looks like this:

     (find-file-read-only . ido)

That's it, now `find-file-read-only` is now using ido an `find-file` (because you did nothing)
is using `helm-mode`.

Now you want `find-alternate-file` to not use ido and to not use helm, only the vanilla emacs
completion:
Add an entry to `helm-completing-read-handlers-alist` like this:

     (find-alternate-file . nil)

# Usefuls extensions

You will find many helm extensions available from MELPA, many are providing features already
implemented in helm itself, so before installing helm extensions, be sure feature is not already
implemented in helm.
Helm extensions provided in emacs-helm organization are generally well maintained and follow
the helm development.

# Interaction of helm with other emacs extensions

## linum-relative

You can use linum-relative in helm by enabling it `helm-linum-relative-mode` :


Once the mode enabled with `(helm-linum-relative-mode 1)` you will see the relative candidates numbers
in your helm buffers, you can jump to the nine numbered candidates before or after current selection 
(the line highlighted in your helm buffer) by using `C-x <n>` for the ones before selection and `C-c <n>` for the ones after.

# The Helm workflow with files, directories and buffers

Old helm users were used to throw many sources in one buffer (e.g helm-mini, helm-for-files)
and just type in pattern to find their files, and use dired to open their directories.
This approach is like in emacs based on default-directory and current-buffer and limit you to this
zone, thus it leave tons of dired buffers open.
Also one of the thing people like which is particularly inefficient is running helm-locate at the same
time with all others source, an alternative of this have been done with `helm-multi-files` which prevent
running locate at the same time with all other sources, but it is not the best you can do with helm.

The new approach is using `helm-find-files` as a starting point and never open a dired buffer.
You can see `helm-find-files` like a virtual dired buffer that you can use anywhere.
From `helm-find-files`, you have access to many other helm commands (e.g grep, locate, find, etc...) and
you are not limited to current directory, you can for example mark several files from different directories and
run helm grep on them.
Always from `helm-find-files` you can run `C-x C-d` (`helm-browse-project`) which allow you to see
all buffers under this directory and all files in project.
If you use [helm-ls-git](https://github.com/emacs-helm/helm-ls-git) and [helm-ls-hg](https://github.com/emacs-helm/helm-ls-hg)
the files under this directory will be shown using the corresponding backend, otherwise, if the directory is not
under version controls you will have to give a prefix arg the first time you run `C-c C-d` to see all files under
this directory (recursively).
At any time, you can switch back to `helm-find-files` using `C-x C-f`.
During this session you can also switch back to the resumed helm sources you ran previously using `C-x C-b`, or the very last
with `C-x b`.
The history of your directories from `helm-find-files` is accessed with `M-p` and the full history of files (`file-name-history`) is
accessed via `C-c h`.

# Usefuls links

You can have infos about helm on Github.
 <https://github.com/emacs-helm/helm>

 And a very detailed tutorial about the possibilities of Helm by the user Tuhdo:
  <http://tuhdo.github.io/helm-intro.html>

You can ask on the helm mailing-list by subscribing at:
 <https://groups.google.com/group/emacs-helm?hl=en>

Or at gmane: [gmane.emacs.helm.user](http://dir.gmane.org/gmane.emacs.helm.user)

!REF

[1]: https://github.com/emacs-helm/helm/blob/master/doc/Home.mdpp
[2]: https://github.com/thierryvolpiatto/markdown-pp#readme
[mental1]: https://github.com/emacs-helm/helm/issues/495
[mental2]: https://github.com/emacs-helm/helm/issues/222
[mental3]: https://groups.google.com/forum/#!topic/emacs-helm/zaBbg2tFAuM