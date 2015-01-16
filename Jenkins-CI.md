To quote http://jenkins-ci.org/ jenkins is used to build/test software projects continuously and monitor executions of externally-run jobs.

# Install on Ubuntu
Run the following with sudo.
```bash
echo "install jenkins"
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | apt-key add -
rm -rf /etc/apt/sources.list.d/jenkins.list
echo "deb http://pkg.jenkins-ci.org/debian binary/" > /etc/apt/sources.list.d/jenkins.list
apt-get update
apt-get install -y --force-yes jenkins
```

# Install on Windows
Download from http://mirrors.jenkins-ci.org/windows/latest and follow the instructions.

# Configure after Install
Jenkins will be accessible at http://localhost:8080.  Browse to it and configure however you want.

## Security
If you want you can add security.  An easy setup is:

* Go to "Manage Jenkins -> Configure Global Security"
* Check on "Enable Security"
* Access Control, Security Realm, "Jenkins’ own user database"
* Authorization "Logged-in users can do anything"
* Add a user (make sure the user is created first)

## Plugins
You will what to install a few plugins to use jenkins with most projects.

Browse to the plugin sections "Manage Jenkins -> Manage Plugins -> Available" and install
* Git Plugin
* Github Plugin
* Nunit Plugin
* MSBuild plugin

Those you will probably want with every install.  Other plugins that are very useful include
* Build Monitor Plugin
* Build Pipeline Plugin
* Copy Artifact Plugin
* Github Pull Request Builder
* Parameterized Trigger plugin
* Publish Over SSH
* ThinBackup

### Global Configure (eg. git, ssh, email, urls, credentials, etc.)

Browse to the Configure System section "Manage Jenkins -> Configure System".  Fill in your
* Email settings
* MsBuild settings
* Git credentials
* Ssh sites and credentials
* Anything else you want to work