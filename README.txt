ABOUT
=====

Latest version can be accessed at https://cygwin-portable.sourceforge.io/

Setup script that installs a portable cygwin with optional PortableApps.com platform integration.

Checkout or download the cygwin-portable-setup.cmd file and copy it to to the installation root. The installation root of this script is the current directory from which the script is executed. If this script is used for integrating with a PortableApps.com installation, copy this script to X:\PortableApps\CygwinPortable and execute from there

LICENSE: Apache Public License 2.0 http://www.apache.org/licenses/LICENSE-2.0
Developed by Dr. Tushar Teredesai
The code is based on the methodology of the following two projects:
  https://github.com/vegardit/cygwin-portable-installer
  https://github.com/zhubanRuban/ConCygSys


CONFIGURATION OPTIONS:

Select URL to the closest mirror from https://cygwin.com/mirrors.html
CYGWIN_MIRROR=http://mirrors.kernel.org/sourceware/cygwin

Choose a user name under which cygwin will run
CYGWIN_USERNAME=admin

Select the default set of packages to be installed. Additional packages can be installed later.
CYGWIN_PACKAGES=bash-completion,bc,curl,cygutils-extra,dos2unix,less,openssh,ping,rsync,time,unzip,vim,w3m,wget,zip

If set to "yes", apt-cyg will be downloaded and installed
CYGWIN_INSTALL_APT=yes

If set to 'yes', X server and related packages will be installed
CYGWIN_INSTALL_X=yes

If set to 'yes', files for PortableApps.com integration will be created
CYGWIN_INSTALL_PAF=yes

Default path, add additional directories if required
CYGWIN_PATH=%%SystemRoot%%\system32;%%SystemRoot%%


VERSION HISTORY:
20190124 Initial Release
20190603 Remove obsolete option --use-setuprc from apt-cyg
20190604 Remove screen from pkgs installed by default
20190618 Cleanup tmp dir
20190625 Use explicit paths in init
20200720 Trim default pkgs to install
20210325 Add libiconv to pkg list if apt-cyg is selected
20210330 Add launcher for mintty
