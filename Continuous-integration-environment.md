### Continuous integration for OpenQuake 

The [Continuous integration](http://ci.openquake.org) server for OpenQuake uses [Jenkins](http://jenkins-ci.org/) for building and testing.

We're using a pretty basic installation of Jenkins. See [Jenkins installation instructions](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu).

We have security enabled such that only superusers can change Jenkins configurations via the web interface (under Manage -> Configure System in the Jenkins web interface):
![OpenQuake CI security settings](https://github.com/gem/oq-engine/wiki/images/jenkins_security.png)

### Continuous integration for long-running tests

For tests which take a long a time to run, we have a special Jenkins configuration which executes all of the build/test steps on a dedicated machine.

See:

[Long-running test server config](https://github.com/gem/oq-engine/wiki/Continuous-integration-environment-for-long-running-tests)

[Long-running test Jenkins dashboard](http://ci.openquake.org/job/oq-engine-LRT/)
