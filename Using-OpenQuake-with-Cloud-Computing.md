## Overview
<p>
If users do not wish to natively install OpenQuake on their operating system GEM-MF (Global Earthquake Model - Model Facility) is offering another solution we are calling OATS (OpenQuake Alpha Testing Service). OATS is intended to provide GEM stakeholders a cloud based solution to easily access OpenQuake. The only prerequisite is a connection to the internet and a SSH client. To get started please apply for an account at <a href="http://openquake.org/download/alpha-testing-services/" target="blank">here</a>. Once we supply you with an account, username and password, you can follow the instructions here.</p>

## Getting started
<p>Download and intall the SSH client of your choice, for windows operating systems we suggest <a href="http://download.cnet.com/PuTTY/3000-7240_4-10808581.html?tag=mncol;1" target="_blank">Putty</a>. Linux and Mac OSX users can use the Terminal which is included in all versions of Mac OSX (Utlities folder) and in Linux distributions.</p>
<p>The putty setting should look something like this (windows users only):</p>
![putty settings](http://openquake.org/wp-content/uploads/2011/07/putty-settings.png)
<p><b>NOTE</b> when you enter your <b>password</b> in Putty you must type it out, copy and pasted password will not be accepted </p>
Within your SSH client, access your OATS account by typing the following text followed by your password:

<pre>
ssh YOURACOUNT@IPADDRESS
</pre>
Example:
<pre>
ssh wyss@173.75.183.121
173.75.183.121's password:
</pre>
You can change your password with:
<pre>
passwd
</pre>

Output:
<pre>
Changing password for vivek
(current) UNIX password:
Enter new UNIX password:
Retype new UNIX password:
passwd: password updated successfully
</pre>

##Accessing the server

<p>Mac OSX users can mount their remote OpenQuake working directory into Finder using a small application called MacFusion. This will allow you to drag and drop files into the remote server without leaving the Finder. You can also edit files remotely without downloading, editing and uploading. </p>
<p>To get started download and install <a href="http://macfusionapp.org/" target="_blank">MacFustion</a> and <a href="http://code.google.com/p/macfuse/downloads/detail?name=MacFUSE-2.0.3%2C2.dmg&can=2&q=" target="_blank">MacFuse</a>. You can find a comprehensive guide <a href="http://www.turingtarpit.com/2009/04/mounting-remote-filesystems-on-osx-leopard-using-sshfs-macfuse-and-macfusion/" target="_blank">here</a>. Here is an example of how your MacFusion connections would look like: </p><p><img src="http://openquake.org/wp-content/uploads/2011/07/MacFusion.png" style="float:right" alt="MacFusion image" /></p>

<p>For Windows users you can access the server with any FTP client, we would recommend <a href="http://download.cnet.com/FileZilla/3000-2160_4-10308966.html?tag=mncol;1" target="_blank">Filezilla</a>, <a http://wiki.filezilla-project.org/Using" target="_blank">here</a> you can find a guide to using Filezilla. The Filezilla connection configuration could look similar to this:</p>
![FTP settings](http://openquake.org/wp-content/uploads/2011/07/FTP_settings.png)

<p>Once you are connected to the OATS server you can upload input fils by navigating to the remote site such as: '/usr/openquake/YOURACCOUNT/YOURWORKINGDIR/'</p>
<p>you can also download completed results the same way by navigating to the remote site such as: '/usr/openquake/YOURACCOUNT/YOURWORKINGDIR/computed_output'</p>
In Filezilla this setting can be adjusted like this:
![Filezilla settings](http://openquake.org/wp-content/uploads/2011/07/Filezilla.png)
<p>
Once you have navigated to your source model directory, in Filezilla you can bookmark this location by selecting the bookmark tab and clicking on 'Add Bookmark...'</p>
![bookmark settings](http://openquake.org/wp-content/uploads/2011/08/Screen-Shot-2011-08-31-at-10.22.42-AM.png)

## Workflow
### Adding source models to your directory
Using the Terminal or Putty, change to your user account directory:

<pre>
cd /usr/openquake/YOURACCOUNT/
</pre>

and add your input models with Filezilla by adding sub-directories with meaningful names, or add your input models directly within your terminal e.g.:

<pre>
cd /usr/openquake/YOURACCOUNT/
mkdir YOURWORKINGDIR
cp -a &lt;some-path&gt;/demos_1_9_11/classical_psha_simple YOURWORKINGDIR
</pre>

### View available demo calculations
<p>To view the demo calculations that are provided with an OATS account:</p>
<pre>
cd /usr/openquake/YOURACCOUT/demos_1_9_11/
</pre>
then
<pre>
ls
</pre>
The output should look like this:
<pre>
area_source_demo_hazard    deterministic_event_based_risk
classical_psha_based       probabilistic_event_based
classical_psha_based_risk  probabilistic_event_based_risk
complex_fault_demo_hazard  simple_fault_demo_harzard
deterministic_event_based
</pre>
### Running calculations
**note:** to run a calculation you MUST be in the **/usr/openquake** directory

<p>Assuming you have a valid input model in the `/usr/openquake/YOURACCOUT/WORKINGDIR/` directory you may start a calculation by running a command like:</p>

<pre>
cd /usr/openquake
openquake --config_file=YOURACCOUNT/demos_1_9_11/classical_psha_based/config.gem --noinclude_defaults --output_type=xml
</pre>

You can view and download the calculation results in Filezilla by navigating to /usr/openquake/YOURACCOUNT/YOURWORKINGDIR/computed_output, or view them directly in the terminal:
<pre>
cd /usr/openquake/YOURACCOUNT/demos_1_9_11/classical_psha_based/computed_output
</pre>
then
<pre>
ls
</pre>

In case of errors and/or a hung-up calculation please take a look at the log file:

<pre>
less /var/log/celeryd.log
</pre>

Tip: look for errors at the end of the log file (e.g. by typing the letter `G` while viewing the log file using the `less` utility).

## FAQ
error:<pre>redis.exceptions.ConnectionError: Error 111 connecting localhost:6379. Connection refused.
</pre>
This indicated that the redis key value store (a dependency of the OpenQuake system architecture) is not running. Please contact the OATS system administrator via the OATS malling list.
## Getting help

Help is available either through our [mailing list](http://groups.google.com/group/openquake-dev) or on `irc.freenode.net` (freenode network) in the `#openquake` channel.

When asking for help please let us know what version of OpenQuake you are running. The version information can be obtained as follows:

<pre>
openquake --version
</pre>

The output should be similar to

<pre>
OpenQuake version 0.3.9, released 2011-06-06T10:54:54
</pre>

In case you ask for help on the mailing list please attach the (zipped) `/tmp/celeryd.log` file to the email.