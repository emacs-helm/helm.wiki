
# Table of Contents

    1.  [Tip](#orgb7513e0)
1.  [Buffers by major mode](#org1313d18)
2.  [Buffer face](#org1ce6ef9)
3.  [Hide buffers](#org84327d7)

The `helm-buffers-list` command is Helm's version of `switch-to-buffer` or `list-buffers`. By default, it is bound to `<helm-prefix> C-x C-b`.

The `helm-mini` command displays buffers and recently visited files. It may be more useful than `helm-buffers-list`.


<a id="orgb7513e0"></a>

## Tip

-   Use `helm-mini` instead of `helm-buffers-list`.


<a id="org1313d18"></a>

# Buffers by major mode

To find buffers by major mode, we can use a pattern for the major mode name, regexps, or both.

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Desired Buffers</th>
<th scope="col" class="org-left">Pattern</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">`emacs-lisp-mode`</td>
<td class="org-left">\*lisp</td>
</tr>


<tr>
<td class="org-left">`emacs-lisp-mode` or `sh-mode`</td>
<td class="org-left">\*lisp,sh</td>
</tr>


<tr>
<td class="org-left">Name starts with "helm"</td>
<td class="org-left">^helm</td>
</tr>


<tr>
<td class="org-left">Name excludes "lisp", "info"</td>
<td class="org-left">\*!lisp,!info</td>
</tr>
</tbody>
</table>

Patterns can be combined. For example, for buffers in `emacs-lisp-mode`, match "helm", and end in "foo", the pattern is:

> \*lisp helm foo


<a id="org1ce6ef9"></a>

# Buffer face

The buffer's face indicates its state. The faces depend on the Emacs theme; some examples are below:

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">Color</th>
<th scope="col" class="org-left">State</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">Modified</td>
<td class="org-left">Orange</td>
</tr>


<tr>
<td class="org-left">Modified by external program</td>
<td class="org-left">Red</td>
</tr>
</tbody>
</table>


<a id="org84327d7"></a>

# Hide buffers

The customizable variable `helm-boring-buffer-regexp-list` stores regexps indicating "boring" buffers that Helm should not display.

