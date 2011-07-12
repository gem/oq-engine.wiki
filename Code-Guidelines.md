**Code Development**

<a http://github.com/gem/opensha" target="_blank">OpenSHA-lite</a>

<a https://launchpad.net/" target="_blank">Launchpad</a>

The OpenQuake project uses [Launchpad](https://launchpad.net/) as a web based development and maintenance management system. It can be viewed [here]
(https://launchpad.net/openquake).

**Source Code Guidlines**
For the code that is written in Python we ask that code contribution follow the [Pep 8](http://www.python.org/dev/peps/pep-0008/) guidelines.

**Source Code Documentation**
The projects source code documentation is generated using [Sphinx](http://sphinx.pocoo.org/), please reference their documentation to get started.

**Test Coverage**
OpenQuake uses [Hudson](http://wiki.hudson-ci.org/display/HUDSON/Meet+Hudson) as a code test coverage management tool.

_How we test_

* Every patch is reviewed by other developers
* Every merge triggers a full test suite run
* Every failure or error sends notifications

_What do we test?_

* Code correctness (unit and integration testing)
* Code completeness (coverage and smoketests)
* Code quality (pylint, pep8, ect.)

Back to [Wiki Home](https://github.com/gem/openquake/wiki)