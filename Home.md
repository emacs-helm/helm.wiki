<h1>Welcome to the Emacs-helm wiki!</h1>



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

Once you have the helm directory, `cd` into it and run `make`.
Edit your `init.el` file and add:

```emacs-lisp
(add-to-list 'load-path "/path/to/helm/directory")
(require 'helm-config)
```

For a quick try, you can also run the shell script provided with helm if your system support it:

    ./emacs-helm.sh

NOTE: If you install Helm in a different way using your own autoloads and personal configuration,
      be sure to know and understand what you are doing, otherwise expect diverse bugs and failures.
      You are warned!

# Emacs completion vs Helm

Emacs' default minibuffer completion is subtly different to Helm, and many
([1][mental1], [2][mental2], [3][mental3]) new comers struggle with the difference.

## Emacs default completion is **minibuffer centric**

Emacs helps you narrow down your selection by transforming your minibuffer
input when you hit `<tab>`.  And then your give it some more detail and hit
`<tab>` again, until finally,the **minibuffer** contains the desired input and
you hit `<enter>` to select it.

## Helm is **completion window centric**

In Helm, you don't pay attention to the minibuffer.  Instead, you look at the
completion window *and* the currently highlighted item.

You narrow the list shown in the **completion window** by providing more input.

When the item is close enough to the current highlight, you navigate to it
with `<C-n>` and hit `<enter>` to select it.

## The key implications of the helm "mental model"

1. `<tab>` is not needed to expand the minibuffer input.

    - The minibuffer need not *ever* contain the selection you want, so
      there is no point in transforming it.

2. Therefore `<tab>` is used to select a different action in Helm.

    - In Emacs completion, there is only one action available, but Helm
      offers many actions.
    - This is a feature.  Please don't ask how to make `<tab>` do expansion.

# General helm commands

 Helm needs you to remember only a few binding unlike all other Emacs
applications. Thus, all bindings are auto documented.

By default, Helm shows you the most useful bindings in the mode-line.
You will see some more specific commands in the header of the helm
buffer.

So when helm starts, you have to remember:

-   Access to action menu with

        TAB

-   Use persistent actions with

        C-z

-   Mark candidate with

        M-<SPACE>

So there are three bindings to remember and they are also documented
in mode-line. For more, hitting

        C-h m

while in helm session will show you all other bindings.

## Yanking text

To yank the symbol at point from `helm-current-buffer` (i.e. buffer where a
helm command originated) to minibuffer:

        M-n

To append the next word at point from `helm-current-buffer` to minibuffer:

        C-w

# Overview of preconfigured helm commands

 To start with helm, a set of commands have
been set for you in the helm menu. The bindings of all these commands are
prefixed with `helm-command-prefix-key` (default to `C-x c`).

To discover more helm commands run `helm all commands`
(helm-execute-helm-command) from the menu. Or run helm-M-x (`helm-command-prefix-key` `M-x`) and type helm.

Typing `helm-command-prefix-key` before a normal command like `M-x`
will run the helm version of that command: `helm-M-x`. If you prefer
the helm version of a command, you should bind it to something more
convenient like `M-x`. To replace the Emacs original keybinding, paste
this in your init.el:

    (global-set-key (kbd "M-x") 'helm-M-x)

# Helm Find Files

 `helm-find-files` provides you with a way to navigate in your file
hierarchy easily. All the actions you can apply to files from here are
described in this section.

You can find it in the menu under `helm-command-prefix-key` or
 as the keychain `C-x C-f`.

If you prefer the helm version of the file finder, you can bind it to
C-x C-f to replace the standard find-file:

    (global-set-key (kbd "C-x C-f") 'helm-find-files)

It also works well with tramp. Try it!

NOTE: Starting helm-find-files with C-u will show you a little history
of the last visited directories.

## Navigation

 Helm-find-files does not start your working directory at / but on
default-directory or thing-at-point which it gets from ffap. If you
are on a url, a mail address, etc... it will do the right thing.

`helm-find-files` works like find-file (C-x C-f), but if you use it with
helm-match-plugin.el, you have to add a space and then the next part of
pattern you want to match:

Example:

    Find Files or url: ~/
    Shows everything in ~/ directory.

    Find Files or url: ~/des
    Will show everything beginning with "des"

    Find Files or url: ~/ esk
    (Notice the space after ~/) will show everything containing esk.

    Find Files or url: ~/ el$
    Will show everything ending with el


Inside the `helm-find-files` buffer, you can move your selected row up
or down with C-n C-p or arrow keys. When a row is selected, `C-z` performs the
default action, which is different depending on the context.

When you are on a file, `C-z` will show only this file-name in the
helm buffer. On a directory, `C-z` will step down into this directory
to continue searching in it. On a symlink, `C-z` will expand to the
true name of symlink (moving your mouse cursor over a symlink will
also show the true name).

So it is quite easy to navigate in your files with helm-find-files.

C-. will navigate to the root of current dir or to precedent level of
dir. A common operation is to hit C-z and then return immediately where
you were with C-. instead of erasing minibuffer input with DEL. On
non-graphic displays, it is bound to C-l. If `helm-ff-lynx-style-map`
is non–nil, you will be able to use `left` instead of C-l and `right`
instead of C-z.

## Jump with nth commands

 Take advantage of the second, third and 4th actions
in helm. Instead of opening action menu with TAB, just hit:

`C-e` for 2th action
`C-j` for 3th action

You can bind 4th action to some key like this:

    (define-key helm-map (kbd "<C-tab>") 'helm-select-4th-action)

## Helm find files action shortcuts

 Instead of having to open action pannel with
TAB, you have some convenients shortcuts to quickly run actions. Use C-c
? from an helm-find-files session to have a description.

## Turn in image viewer

 You can turn helm-find-files in a nice
image-viewer.

Navigate to your image directory, then type C-u C-z on first image. Now
turn on `follow-mode` with C-c C-f. You can now navigate in your image
directory with arrow up and down or C-n C-p. Don`t forget also to use
C-t to split you windows vertically if needed.

You will find also two actions to rotate image in action menu. To use
these actions whitout quitting, use M-l (rotate left) and M-r (rotate
right). Of course M-l and M-r have no effect if candidate is not an
image file.

Don`t forget to use C-t to split windows vertically, and then

    `C-}' and `C-{'

to narrow/enlarge helm window.

NOTE: It use image-dired in background, so if image-dired doesn't work for
some reason, this will not work too. Be sure to have Imagemagick package
installed.

## Serial rename

 You can rename files with a new prefix name and by
incremental number. The marked files will be renamed with a new prefix
name and starting at the start-number you have chosen.
 Note that the marked files are in the order of the selection you did,
this allows you to reorder files.
 If you mark files in other directories than the current one, these
files will be moved or symlinked to current one.

TIP: If you have more than 100 files to serial rename, start at 100
instead of 1 to have your directory sorted correctly.

You have three ways to serial rename:

-   By renaming: All the file of others directories are moved to the target
    directory.

-   By symlinking: All the files that are not files of the target
    directory will be symlinked, others will be renamed.

-   By copying: All the file of others directories are copied to
    target directory.

Example of Use:
 I want to create a directory with many symlinked images coming from
various directories.

1) C-x C-f (launch helm-find-files)

2) Navigate to the place of your choice and write new directory name
    ending with `/` and press RET.

3) Navigate and browse images, when you want an image mark it, you can
    mark all in a directory with M-a.

4) When you have marked all files, choose `serial rename by symlinking`
    in action menu.

5) Choose new name and start number.

6) Navigate to initial directory (where files will be
    renamed/symlinked) and RET.

7) Say yes to confirm, that`s done.

8) Start viewing your pictures.

## Open Files Externally

 In action menu of helm-find-files, you will find an action to open
a file with an external program. If you have no entry in .mailcap or
/etc/mailcap, you will enter an helm session to choose a program to
use with this kind of file. It will offer to you to save settings to
always open this kind of files with this program. Once configured, you
can however open the files of same extension with some other program
by forcing helm to choose program with C-u.

NOTE: You can open files externally with `C-c C-x` from
helm-find-files.

## Eshell command on files

 You can run eshell-command on files or marked files, the command you
use has to accept one file as argument. The completion is made on
your eshell aliases. This allow you creating personal actions for
`helm-find-files`.

## Why Eshell

-   Because eshell allow you to create aliases.

-   Because eshell accept shell commands but also elisp functions.

All these command should end with `$1`.

You will have completion against all these aliases once eshell is loaded (start it once before using
helm-find-files).

## Setup Aliases

 Go in eshell, an enter at prompt:

    alias my_alias command $1

NOTE: don`t forget to escape the $.

See the documentation of Eshell for more info.

## Problem starting Eshell

 Eshell code is available (autoloaded) only when you have started once
eshell. That`s annoying like many autoloaded stuff in Emacs.

Here how to start Eshell at Emacs startup:

Add this to your `init.el`:

```emacs-lisp
(add-hook 'emacs-startup-hook (lambda ()
                                (let ((default-directory (getenv "HOME")))
                                  (command-execute 'eshell)
                                  (bury-buffer))))
```

## Copy Files

 It is a powerful feature of helm-find-files as you can
mark files in very different places in your file system and copy them in
one place.

Dired is not able to do that, you can mark files only in current dired
display and copy them somewhere.

So, easy to use, just mark some files, and hit copy files in the action
menu. That will open a new helm-find-files where you can choose
destination.

## Rename Files

Just mark some files, and
hit rename files in the action menu. That will open a new
`helm-read-file-name` where you can choose destination.

## Symlink Files

Just mark some files, and hit symlink or relsymlink
files in the action menu. That will open a new helm-find-files where you
can choose destination.

## Hardlink

Just mark some files,
and hit hardlink files in the action menu. That will open a new
helm-find-files where you can choose destination.

## Follow file after action

 A prefix arg on any of the action above, copy,
rename, symlink, hardlink, will allow you to follow the file. For
example, when you want to copy an elisp file somewhere and you want to
compile it in this place, hitting C-u RET will bring you in this place
with the file already marked, you have just to go in action menu to
compile it.

## In Buffer File Completion

 In any buffer and even in minibuffer if you have
enabled recursive-minibuffer

    (setq enable-recursive-minibuffers t)

You can have completion with C-x C-f and then hit tab to choose action
`Complete at point`
 once you have found the filename you want. `Create File`
 Navigate to the directory where you want to create
your new file, then
 continue typing the name of your file and type enter.
 NOTE: If your filename ends with a / you will be prompt to create a new
directory.

## Create Directory

 Navigate to the directory where you want to
create your new directory,
 then continue typing the name of new directory - parents accepted -
 and end it with / type enter, you will be prompt to create your new
directory (possibly with parents).

## Ediff files

 Well, that is easy to use, move cursor to a file, hit
ediff in action menu, you will jump in another helm-find-files to choose
second file.

## Ediff merge files
move cursor to a file, hit ediff merge in action menu, you will jump in another
helm-find-files to choose second file.

## Browse archive with avfs

If you have installed avfs (See: http://sourceforge.net/projects/avf)
you can browse archives in your directory .avfs once it is mounted with
`mountavfs`.

Just move on the archive filename and press C-z (persistent action) and
you will see in helm buffer the subdirectories of archive, just navigate
inside as usual.

## Helm write buffer

 That is a replacement of standard `write-buffer`
Emacs command with helm completion.

## Helm insert file

 That is a replacement of standard `insert-file`
Emacs command with helm completion.

# Copying, deleting part of all minibuffer-contents

You can delete the minibuffer contents with `C-k` bound to `helm-delete-minibuffer-contents`
You can customize how it behave with  `helm-delete-minibuffer-contents-from-point`, which when
non-nil allow deleting from point to end of minibuffer instead of deleting the whole contents.

If you want to copy the minibuffer contents, or parts of it (e.g while renaming a file) helm doesn't
provide a way to mark/copy/kill a region in minibuffer, best is to use an external program for this, namely
[zop-to-char](https://github.com/thierryvolpiatto/zop-to-char).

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
- [Helm Find Files](#helm-find-files)
    - [Navigation](#navigation)
    - [Jump with nth commands](#jump-with-nth-commands)
    - [Helm find files action shortcuts](#helm-find-files-action-shortcuts)
    - [Turn in image viewer](#turn-in-image-viewer)
    - [Serial rename](#serial-rename)
    - [Open Files Externally](#open-files-externally)
    - [Eshell command on files](#eshell-command-on-files)
    - [Why Eshell](#why-eshell)
    - [Setup Aliases](#setup-aliases)
    - [Problem starting Eshell](#problem-starting-eshell)
    - [Copy Files](#copy-files)
    - [Rename Files](#rename-files)
    - [Symlink Files](#symlink-files)
    - [Hardlink](#hardlink)
    - [Follow file after action](#follow-file-after-action)
    - [In Buffer File Completion](#in-buffer-file-completion)
    - [Create Directory](#create-directory)
    - [Ediff files](#ediff-files)
    - [Ediff merge files](#ediff-merge-files)
    - [Browse archive with avfs](#browse-archive-with-avfs)
    - [Helm write buffer](#helm-write-buffer)
    - [Helm insert file](#helm-insert-file)
- [Copying, deleting part of all minibuffer-contents](#copying-deleting-part-of-all-minibuffer-contents)
- [Helm M-x](#helm-m-x)
- [Query replace regexp](#query-replace-regexp)
    - [Save regexp as string](#save-regexp-as-string)
- [Helm locate](#helm-locate)
    - [Configure](#configure)
    - [Search files](#search-files)
    - [Launch grep](#launch-grep)
    - [Use a local locate DB](#use-a-local-locate-db)
    - [Windows specificity](#windows-specificity)
- [Helm findutils](#helm-findutils)
- [Browse projects with helm](#browse-projects-with-helm)
- [Helm for buffers](#helm-for-buffers)
    - [Boring buffers](#boring-buffers)
    - [Search buffers by major-mode](#search-buffers-by-major-mode)
    - [Different colors for buffers](#different-colors-for-buffers)
- [Use migemo in helm](#use-migemo-in-helm)
- [Special commands](#special-commands)
- [Helm Resume](#helm-resume)
- [Other tools](#other-tools)
- [Helm mode](#helm-mode)
    - [Customize how helm-mode behave](#customize-how-helm-mode-behave)
        - [Use helm-mode and ido-mode](#use-helm-mode-and-ido-mode)
- [Completion in emacs shell](#completion-in-emacs-shell)
- [Usefuls extensions](#usefuls-extensions)
- [Interaction of helm with other emacs extensions](#interaction-of-helm-with-other-emacs-extensions)
    - [linum-relative](#linum-relative)
- [The Helm workflow with files, directories and buffers](#the-helm-workflow-with-files-directories-and-buffers)
- [Usefuls links](#usefuls-links)

<!-- markdown-toc end -->
# Helm M-x

 It is bound to `helm-command-prefix-key` `M-x`, you should bind it to `M-x`.

Features:

-   You can use prefix arguments during M-x session and they are shown in `mode-line`.

-   C-z is a toggle documentation for this command

-   The key binding of command are shown.

-   Smart sorting.

_NOTE:_ Prefix args passed before calling `helm-M-x` have no effects.
Passing the prefix args AFTER calling `helm-M-x` allow you to read the documentation
of the command you want to run and know exactly what effect they have.

How do you select a command without executing it, so that you can pass a prefix to it? Once
you have narrowed it down from the list of candidates, type `C-c C-y` on the highlighted command, so that the command is placed in the minibuffer, and now use the prefix you want (e.g., `M-9` or `C-u` or whatever). (That you can use `C-c C-y` is something you find if you do `C-h m` after `helm-M-x`).

# Query replace regexp

 Write your regexp in helm-regexp, when it
match what you want, you can run query-replace from action menu. NOTE:
Before running helm-regexp, you can select a region to work in, that
will narrow this region automatically. {Save regexp as sexp}
 When you use this, it will save your regexp for
further use in lisp code, with backslash duplicated.

## Save regexp as string

 Save the regexp as you write it.

# Helm locate

 First be sure you have `locate` installed on
your system. Most GNU/Linux distros come with locate included, you update
or create the database with `updatedb` command.

## Configure

You can configure the `helm-locate-command` depending on which locate version you use.
Our default setting work on most locate versions and variants, however on most recents
versions you may want to use multi matching with the "--regex" option not available
on old versions:

    (setq helm-locate-command "locate %s -e -A --regex %s")

## Search files

To use, just launch

    M-x helm-locate

Then enter filename at prompt. It will search this pattern entered
also in directory and subdirectory names. To limit your search to
basename, add `-b` after the pattern. The search is performed on all
files known to the database. They maybe not exist anymore, so to
limit to really existing files add `-e` after the pattern. To limit your
search to specific number of results, use `-n` after your pattern with
the number of results you want.

Example:

    Pattern: emacs -b -e -n 12

You can also launch `helm-locate` from `helm-find-files`, just do `C-x C-f`.
(With a prefix arg it will let you choose a local DB file)

## Launch grep

When the search is done, you can search in a specific file or directory with
grep that you will find in action menu (TAB).

-   NOTE:You can now launch grep with (C-u) M-g s without switching to
    the action pannel.

## Use a local locate DB

You can specify a `locate` database with prefix argument ARG (C-u). Many
databases can be used: navigate and mark them. See also
`helm-locate-with-db`.

To create a user specific db, use:

    updatedb -l 0 -o dbpath -U directory

Where `dbpath` is a filename matched by `helm-locate-db-file-regexp`

## Windows specificity

On Windows you should use Everything program that mimics locate, it is very
fast and you don't need to update database manually. To use with
helm-locate, you will need his command line named `es`. Be sure to
modify the PATH environment variable, to include path to the directory
that contain `es`. And be sure too that helm-locate-fuzzy-match is unset. Or
Everything will not give any results.


# Helm findutils

You can use the `gnu find` command easily from `helm-find-files` when you want
to search in subdirectories instead of using helm locate, it is bound to `C-c /`
by default in `helm-find-files`.
The search with this command is actually performed literally, however you can use a space to
match multiple pattern within a line.

- Note: In Windows the Gnuw32 version is not working, you will have to install the msys version.

However the msys `find` isn't available as standalone program,
it can be installed as part of [msys](http://www.mingw.org/wiki/MSYS).
And msys, by itself, is installed using [mingw installer](http://www.mingw.org/).

So one would need to:

1) [download and install mingw installer from here](http://sourceforge.net/projects/mingw/files/latest/download?source=files)

2) install msys `find` using that installer

3) add msys bin directory to PATH (e.g. "C:\MinGW\msys\1.0\bin")

I believe mingw itself wouldn't be required to be installed, but I might be mistaken.

# Browse projects with helm

Helm provide a command to browse your projects, namely `helm-browse-project`.
It supports actually GIT, HG and SVN.
You will have to install the following helm extensions:

- [helm-ls-git](https://github.com/emacs-helm/helm-ls-git)
- [helm-ls-hg](https://github.com/emacs-helm/helm-ls-hg)
- [helm-ls-svn](http://melpa.org/#/helm-ls-svn)

If your directory is not under version control, you can still use `helm-browse-project`
with a prefix arg needed at first call to create recursively the file list of project and cache it.

You can bookmark your directories with `C-x r m` from `helm-find-files`.

Of course you can launch `helm-browse-project` from `helm-find-files` which allow browsing
projects unrelated to your `current-buffer`.

# Helm for buffers

    M-x helm-buffers-list

## Boring buffers

This will show you your buffer list without boring buffers, which are
defined in `helm-c-boring-buffer-regexp`. Use customize as usual.

## Search buffers by major-mode

Once in the helm session, you can narrow your buffer list by
`major-mode`, regexp as usual or both:

Example:

I want to show all my buffer that are in emacs-lisp mode:

    Pattern: *lisp

will show all emacs-lisp and lisp related buffers.

Now I want to limit these buffers to the one that start with `helm`

    Pattern: *lisp ^helm

Now I want to limit these buffers to the one that match `helm` but end with `foo`:

    Pattern: *lisp helm foo

Note the space between `helm` and `foo`.

Now match buffers that are in `emacs-lisp-mode` and `sh-mode` or `shell-mode`:

    Pattern: *lisp,sh

You can use also negation to match all but `lisp` and `info` buffers:

    Pattern: *!lisp,!info

I want to match buffers that match `helm` but not limited to lisp
buffers:

    Pattern: helm

## Different colors for buffers

-   If a buffer is modified, it will show up in orange.

-   If a buffer have been modified by some external program (e.g sed) in
    the back of Emacs, it will show up in red.

-   Non–buffer file, Directory and files have differents face.

# Use migemo in helm

To use migemo in helm you have to install [migemo.el](https://github.com/emacs-jp/migemo)
and ensure it is configured properly.
Once done all you have to do is enable `helm-migemo-mode`.

`helm-migemo-mode` will activate migemo support in the following features:

  * kill ring
  * (m)occur
  * buffers
  * helm-find-files (One space after a current path is needed to get candidates via migemo.)
  * Files in current directory
  * file name history (C-c h in helm-find-files)
  * recentf
  * minibuffer history
  * bookmarks
  * filtered bookmarks

To enable migemo in your code, use the 'migemo' slot in your classes or
with the diverses build functions for sources (helm-build-sync-source, etc...).
Only sync-sources and in-buffer sources support migemo.

NOTE: You will find in MELPA helm-migemo.el, this package is deprecated
and not supported by helm, please do not use it.

# Special commands

 Not complete.

`C-h m` will show you all commands available.

# Helm Resume

You can resume an helm session at any moment.

When called with a prefix arg allow choosing among different sessions.

# Other tools

In addition to the above, you will find a bunch of powerful tools that
come with helm, just browse the available helm commands with
`M-x` `helm-`.

Not complete.

# Helm mode

 `helm-mode` will enable
helm completion in all Emacs commands using `completing-read` or `read-file-name`.

Starting with emacs-24.4 `helm-mode` provide also completion with `completion-at-point`
and `completing-read-multiple` by implementing a helm `completion-in-region-function`.

What helm is providing for those native emacs commands is a generic helm function providing
exactly the same feature emacs provides but with helm completion instead of the usual TAB completion
provided by emacs. This generic helm completion have nothing to do with their counterparts provided
natively by helm, e.g `execute-extended-command` vs `helm-M-x`, `find-file` vs `helm-find-files` etc...
even if at first they may look similar. You have better time using and bounding these native helm commands
when they are provided instead of using the generic ones.

e.g:

    (global-set-key (kbd "M-x")                          'undefined)
    (global-set-key (kbd "M-x")                          'helm-M-x)
    (global-set-key (kbd "C-x r b")                      'helm-filtered-bookmarks)
    (global-set-key (kbd "C-x C-f")                      'helm-find-files)

etc...

 To use it:

    M-x helm-mode

Turn it on in `init.el` with:

    (helm-mode 1)

## Customize how helm-mode behave

You can disable or change the completion interface you want to use for a specific command by
customizing `helm-completing-read-handlers-alist`.

See C-h v `helm-completing-read-handlers-alist` for more infos.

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

# Completion in emacs shell

Completion in emacs `shell` is using `completion-at-point`, `helm-mode` provide completion for this
starting from emacs-24.4 and is not available in emacs-24.3.
Same as above, you should use [pcomplete-extension](https://github.com/thierryvolpiatto/pcomplete-extension)
to have a better experience.

# Usefuls extensions

You will find many helm extensions available from MELPA, many are providing features already
implemented in helm itself, so before installing helm extensions, be sure feature is not already
implemented in helm.
Helm extensions provided in emacs-helm organization are generally well maintained and following
the helm development.

# Interaction of helm with other emacs extensions

## linum-relative

You can use linum-relative in helm by enabling it with following code:

```elisp
(defun helm--turn-on-linum-relative ()
  (with-helm-buffer (linum-relative-mode 1)))

(define-minor-mode helm-linum-relative-mode
    "Turn on `linum-relative-mode' in helm."
  :group 'helm
  (if helm-linum-relative-mode
      (progn
        (add-hook 'helm-move-selection-after-hook 'linum-relative-for-helm)
        (add-hook 'helm-after-initialize-hook 'helm--turn-on-linum-relative)
        (add-hook 'helm-after-preselection-hook 'linum-relative-for-helm))
      (remove-hook 'helm-move-selection-after-hook 'linum-relative-for-helm)
      (remove-hook 'helm-after-initialize-hook 'helm--turn-on-linum-relative)
      (remove-hook 'helm-after-preselection-hook 'linum-relative-for-helm)))

```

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