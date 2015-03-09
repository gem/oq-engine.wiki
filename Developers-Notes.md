## guidelines for debian/changelog file

Starting from `oq-engine 1.4`, `hazardlib 0.14.0` and `risklib 0.7.0` it is possible to add new items with description of new functionalities and/or bug fixes to `debian/changelog` file without breaking the continuous integration and including these items in the nightly-build packages changelog when merged.

### keep debian/changelog updated

New items in ```debian/changelog``` are **mandatory** for any pull request with new major functionalities and/or important bug fixes.

New items must be added at the top of the file.

### debian/changelog items format

***
_\<space\>\<space\>_[**_\<author name and surname\>_**]_\<newline (without carriage return)\>_

_\<space\>\<space\>_\*_\<space\>_**_\<feature-bugfix description not exceeding 80 characters\>_**_\<newline (without carriage return)\>_

_\<space\>\<space\>\<space\>\<space\>_**_\<optional description continuation\>_**_\<newline (without carriage return)\>_

_\<space\>\<space\>_\*_\<space\>_**_\<another feature-bugfix description of the same author\>_**_\<newline (without carriage return)\>_

... other features-bugfix descriptions of the same author ...

_\<newline (without carriage return)\>_

***

#### Notes
  * a good item description length is between 1 and 3 or 4 lines
  * no empty lines before a new item
  * just one empty line after a new item

### Example

```
  [Yen-Shin Chen]
  * enable to change the hypocentre location.

  [Marco Pagani]
  * Gridsource added
  * Another important feature to show a coupled item of the
    same author

  [Michele Simionato]
  * Added a test sensitive to the underlying distance libraries
    that allow us to have a more long comment

```
