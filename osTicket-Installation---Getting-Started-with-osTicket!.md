osTicket is a server-based web application, as such, it requires a web-server to run on. The scripting language it was written in requires the web-server to be able to run PHP code. 

osTicket comes with its own web-based installer to help guide you through the installation process without the frustration. While the installer provides step by step guide during the installation process, it's important and helpful to have general knowledge about Web servers, PHP and MySQL.

# Initial Setup
## Prerequisites

To install osTicket, your web server must have PHP 5.6 (or better) and MySQL 5 (or better) installed. If you are unsure whether your server meets these requirements, please check with your host or webmaster before proceeding with the installation.

You will need one MySQL database with valid user, password and hostname handy during installation. MySQL user must have FULL privileges on the database. If you are unsure whether you have these details or if the user has sufficient permissions, please consult your host or database admin before proceeding.

### Windows Recommended Links
* PHP 5.3 for Windows Server via [WPM](http://www.microsoft.com/web/platform/phponwindows.aspx)
* MariaDB 5.5 for Windows Server [MariaDB - 64 bit](https://downloads.mariadb.org/interstitial/mariadb-5.5.37/winx64-packages/mariadb-5.5.37-winx64.msi/from/http://mirror.jmu.edu/pub/mariadb)
 [32 bit](https://downloads.mariadb.org/interstitial/mariadb-5.5.37/win32-packages/mariadb-5.5.37-win32.msi/from/http://mirror.jmu.edu/pub/mariadb)
* PHP Manager for IIS (makes managing PHP on IIS much easier) [here](http://phpmanager.codeplex.com/)

## Getting Started

At this point you should [download the latest version](http://osticket.com/download) of osTicket. 
- Uncompress the and upload files and directories in <code>upload</code> folder to a directory of your choice on your server. For example <code>/osticket/</code>, <code>/helpdesk/</code> or <code>/support/</code> depending on your preference. Basic knowledge of using FTP is a plus at this stage. If you don't know how to use FTP, we would recommend you read the documentation supplied with your FTP client and learn the basics of uploading and setting permissions on files. Talk to your host or system admin for assistance.

- The osTicket installer needs to be able to write and modify <code>ost-config.php</code> found in the include directory. 

### Using the Installation Script

Once all of the above steps are complete, you can complete the installation and basic setup in a web browser. You can invoke the installer by simply browsing the osTicket URL e.g <code><nowiki>http://www.yourdomain.com/support</nowiki></code>. Alternatively you can enter the URL to it into your browser address bar e.g <code><nowiki>http://www.yourdomain.com/support/setup/</nowiki></code>.

osTicket's installation script will attempt to auto-detect paths and any permission issues. Please follow the instructions to finish up the installation process.

* If the script spots any configuration errors then it will not allow you to continue until the errors are corrected.
* If everything checks out, you will be presented with a form to fill in the required information.
* If any errors occurs, go back and check the data entered.
* On valid data the script will create and populate the database plus write a configuration file.

Note that the installer performs basic configuration required to get osTicket up and running. Further configuration is required, post-install, to make the system fully functional.

## Finishing Up

If the setup script has finished running with no errors, then congratulations osTicket is now installed. You can now log in with the username and password you created during the install process. After verifying that the installation completed correctly - your next step should be to fully configure your new support ticket system for use. But before you get to it please take a second to cleanup.

* Change permission of <code>include/ost-config.php</code> to remove write access
* Delete setup directory
* Enable the system

Once you have done the above, you can proceed with the next step

# Post-Install Setup.

Once osTicket has been installed you need to further configure it via admin panel before it is fully usable. Only staff with admin's privileges can access the admin panel. Please use the username and password created during the install process.

[[Email Settings|Email-Config]]
-----------

Setting up your system to accept emails varies from system to system and your personal preference. osTicket allows you to route unlimited number of emails as incoming tickets. For detailed instruction please see [Email Settings Guide.](email_settings "wikilink")

[[Help Topics]]
-----------

In addition to emails, clients/users can also use an online form to create tickets. Help topics helps maps online inquiries to a department and assigns priority without the need for the user to select a department or/and ticket priority. This gives you ability to route inquiries without exposing internal departments.

[[Departments]]
-----------

Departments are used to categorize incoming tickets and also to group staff members. For example you can restrict staff's tickets based on departments. To manage departments go to the **Departments** tab in the **Admin Panel**.

[[Agents]]
-------------

osTicket allows you to add unlimited number of representatives to the system. Each staff member or Agent is assigned to a group and a department which determines their level of permission. Every Agent account can be of type 'Admin' or 'Staff'.

[[System Preferences]]
------------------

To disable or change system settings, go to Settings Tab in **Admin Panel**.


### Installing osTicket Using Fantastico In CPanel

osTicket can also be installed on CPanel based web hosting accounts using Fantastico.From your CPanel, click on Fantastico and follow the instructions to install osTicket.

### Important
* The Fantastico default installation package (as of 9 Jan 2010) installs osTicket with the default email address of support@system.com. If you install using Fantastico, you '''MUST''' immediately change your default email addresses in the main System Preferences and in your Department settings.
* The Fantastico package for osTicket may not be as up to date as the latest release available on osTicket.com. Please check the osTicket.com website for the most up to date version.



### Having Trouble
osTicket can help install and configure osTicket to your needs. Please learn more about our [professional installation services](http://www.osticket.com/support/).

## Self-Help Troubleshooting

If you can not find any solutions to the problem you are having, you can enable the "Show Errors" flags located in <code>/bootstrap.php</code> (or <code>/main.inc.php</code> in older versions):

<pre>#Don't display errors
ini_set('display_errors',0);
ini_set('display_startup_errors',0);</pre>
Change this to:

<pre>ini_set('display_errors',1);
ini_set('display_startup_errors',1);</pre>
Then errors should be displayed either in your web browser or in your server's error.log file.

Moreover, don't forget to check your osTicket Dashboard logs page and your mail server log.
