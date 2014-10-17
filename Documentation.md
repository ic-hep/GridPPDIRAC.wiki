This is the documentation for the features of the GridPP DIRAC module.

#### Fetch pilot job code from a Git repo
The GridPPDIRAC pilot modules have the ability to checkout modules from git (if it's available on the WN) for testing purposes. This feature shouldn't be used for production services.

To control this feature you simply add `-t <repo_url>[@<branch>]` to the Pilot options, which can be specified more than once. If you checkout a module called DIRAC, then this will be used for the main DIRAC code and only the externals will be downloaded over HTTP.

An example configuration might be:  
`/Systems/WorkloadManagement/Devel/Agents/SiteDirector/ExtraPilotOptions = -u http://homes.hep.ph.ic.ac.uk/~sf105/dirac/installSource -t https://github.com/ic-hep/DIRAC.git -t https://github.com/ic-hep/GridPPDIRAC.git@mybranch`

Note that the above example also introduces a -u so that the externals are fetched from a local so that it knows of the existence of the GridPP pilot module (the webserver also has IPv6 support). The ordering of different options isn't important (although the ordering of the -t options does set the order they're checked out in).

#### IPv6 Support

#### Apache frontend
This isn't actually a direct feature of the GridPPDIRAC module, as it requires no changes to the code. These are the steps needed to run apache instead of lighttpd as the frontend for Apache. You'll need the normal hostcert/hostkey/grid certs in /etc/grid-security all owned by root.

* Stop the Web_httpd module if it is running (`sv stop .../start/Web_httpd`)
* Remove the startup/Web_httpd symlink to disable the old webserver.
* Install httpd, mod_ssl.
* If using SELinux, `setsebool -P httpd_can_network_connect=1`.
* Copy dirac.conf to /etc/httpd/conf.d (This can be found in the GridPPDIRAC Extras directory).
* Edit /etc/sysconfig/httpd and export DIRAC_ROOT=<top dirac dir>
* Start Apache.

