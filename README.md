ℍ&ℍwt - HuH Extensions for webtrees - Family Tree Assistant
============================

[![Latest Release](https://img.shields.io/github/v/release/huhwt/huhwt-fta)][1]
[![webtrees major version](https://img.shields.io/badge/webtrees-v2.2-green)][2]
[![Downloads](https://img.shields.io/github/downloads/huhwt/huhwt-fta/total)]()

**English** (Translated by DEEPL) . [Deutsch](./README.de.md) (Original) . 

# Extensions for webtrees admin actions
 * A) Check and display duplicate individuals in the database - **MTV** - MultTreeView
 * B) Check and display unrelated individuals in the database - **UIC** - UnrelatedIndividualsCheck

This is a webtrees 2.2 module - It cannot be used with webtrees 2.1.

Attention:
~~~
  This module requires to be operated in a PHP 8.3-onward system.
~~~

Description
-----------

The **Control panel** view includes a section called **Family trees**, which lists the family trees displayed in your **Webtrees** installation; clicking on a family tree opens the **Manage family trees** view. This view includes a section that provides functions for verifying genealogy data. Two of these functions—**Find duplicates** and **Find unrelated individuals**—have been improved and expanded to display additional information and actions. The functions offered here replace/overlay the built-in functions in Webtrees.

### Find duplicates - MTV
This module covers all the functions of the former **huhwt-mtv** (which will no longer be maintained separately in the future), as described [here](./README-MTV.de.md).

### Find unrelated individuals - UIC
This module introduces a redesigned “ℍ Find unrelated individuals” view.

The view has been expanded to include information on the number of individuals listed in each category. It lists:
 * Total number of individuals in the family tree
 * Total number of individuals connected to the starting person
 * Number of individuals not connected to the starting person

The view can be configured so that you can
 * also list all connected individuals (by default, only the unconnected ones are shown)
 * display aliases for the listed individuals
 * sort the view in ascending order by the number of individuals in the identified groups (by default, the groups are displayed in the order in which they were retrieved from the database.)

##### Notes:
##### If the extension module ['huhwt-cce'](https://github.com/huhwt/huhwt-cce) is installed/activated, you can add the XREFs identifying the displayed individuals to the Clippings cart 'ℍ Clippings cart enhanced'. This option is represented by a shopping basket/shopping cart icon in the view.


Installation and upgrading
--------------------------
... in the usual way: Download the zip file, unzip it into the modules_v4 directory, and that's it. You should remove the existing version completely before.

Thanks
--------------------------

Special thanks to Hermann Harthentaler for testing, suggestions and criticism.

Thanks to TheDutchJewel for the translation into Dutch.

Thanks to BernatBanyuls for the translations into Catalan und Spanish.

Development
-------------------------

[TODO]

...

Bugs and feature requests
-------------------------
If you experience any bugs or have a feature request for this theme you can [create a new issue][3].

[1]: https://github.com/huhwt/huhwt-fta/releases/latest
[2]: https://webtrees.net/download
[3]: https://github.com/huhwt/huhwt-fta/issues?state=open