# Version 2.1 & updates
Unfortunately the original maintainer @baumgarr seems to be currently busy with another stuff and can't be contacted.

I did some bug fixing in [my fork](https://github.com/robert7/nixnote2) and also added some new functions and new AppImage packaging suited for various linux distributions. I also introduced few new bugs :) .. but **all basic functions already seem to be quite stable** (like sync with Evernote, adding/editing notes/search ... all what you would need for daily use).

For anyone interested the in new version of "Nixnote 2.1":
* [How to install](https://github.com/robert7/nixnote2/wiki/HowTo---Run-AppImage) &  [binary downloads](https://github.com/robert7/nixnote2/releases)
  * For Ubuntu users its recommended to install native package from [NixNote PPA](https://github.com/robert7/nixnote2/wiki/NixNote-PPA) (although the AppImage version will also work)
* [New features in v2.1](https://github.com/robert7/nixnote2/wiki/New-features-in-v2.1)
* [Getting started/intro](https://github.com/robert7/nixnote2/wiki/Getting-started)
* [Release notes](https://github.com/robert7/nixnote2/wiki/Release-notes-v2.1)

If you find some problem, you may fill ["new issue"](https://github.com/robert7/nixnote2/wiki/HowTo---create-issue) .. but pls do it in [my fork](https://github.com/robert7/nixnote2). I will try also respond to issues/comments created here in upstream, but as I don't have any access rights, I can't tag the issues nor close them so its becoming a bit cluttered.



# Version 2.0
## Frequently Asked Questions (FAQ)

If you are having an issue using NixNote2, please check here first, to see if it is commonly encountered, a known bug, or something for which we already have a workaround.

## Installation

### How do I install nixnote2 on ...

You'll find instructions for installing from application repositories for common operating systems, including:

* Debian 
* Ubuntu 
* ?ubuntu 
* Arch 
* Gentoo 
* Fedora
* RedHat
* CentOS 

and all their derivatives in the [ReadMe](https://github.com/baumgarr/nixnote2/blob/master/README.md) at the bottom of this GitHub project's home page.

You'll also find builds for many **Linux** flavours and **Windows** in the [sourceforge builds page](https://sourceforge.net/projects/nevernote/files/), but these will not install or update automatically.

## Startup

## Sync

### Invalid Note Structure

If you see the error **Invalid Note Structure** when syncing, this is usually when a note contains invalid markup, as nixnote2 / Evernote only supports a subset of the full HTML markup language. Most people notice this after pasting content into a note that they have copied from a page in a web browser. 

To find the note that is preventing 
Although you can try to work around the issue by using the **View / Show Source** menu option to remove the offending HTML code, most users find it quicker and easier to **Edit / Paste as Unformatted Text** `[CTRL][SHFT][P]` when copying content from their browsers.

There is an open feature request to prevent this happening, [#324](https://github.com/baumgarr/nixnote2/issues/324), but in the mean time you can avoid it with unformatted paste.


### Error creating SSL context

On Windows when I first try to synchronize I got this error `Login failed: Error creating SSL context()`

Some builds of the Windows executable require a DDL - see https://github.com/baumgarr/nixnote2/issues/293 for instructions.

## Other

### Other Known Issues / FAQs

You'll find some other Known Issues and FAQs in the inline documentation for NixNote2. Either use the app menu **Help / User's Guide** or [open it directly from github](https://github.com/baumgarr/nixnote2/blob/master/help/UserDocumentation.pdf) then look towards the end under sections 'Known Issues' and 'Frequently Asked Questions'.

## I'm still having problems

If you have checked the suggestions above, just before creating a new issue, **Search** to see if someone has raised the same issue already - searching yourself is much quicker than waiting for someone to respond...

* click on the [Issues tab](https://github.com/baumgarr/nixnote2/issues) at the top of this screen
* click in the **Filters** box just underneath
* highlight any default filters (triple-click) and delete them
* type in some part of your error message and Enter to search

If you've searched, and no-one else has raised this issue yet, then please create a **New Issue** and we'll try our best to help you out.

### Old notes

These are what used to be on this wiki page before the list of FAQs was created. We should find somewhere else to move these...

Here is an _unofficial_ [list of URLs for NixNote2](../wiki/Locations) (and NixNote and Nevernote) resources.

Currently working on [instructions for building a test version from the latest source](https://github.com/baumgarr/Nixnote2/wiki/Building-from-latest-Git-source-code)
