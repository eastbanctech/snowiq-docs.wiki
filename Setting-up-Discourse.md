# Setting up Discourse
_<a href="https://github.com/discourse/discourse/blob/master/docs/INSTALL-cloud.md">A more detailed version of this step-by-step guide can be found here</a>._  
#

## Initial Setup
1) To begin, connect to the server via SSH in order to get a shell to enter commands.

2) Then, clone the <a href="https://github.com/discourse/discourse_docker">Discourse Docker image</a> and then move into its root folder.

    `git clone https://github.com/discourse/discourse_docker.git /var/discourse`  
    `cd /var/discourse`

3) Run the Discourse launcher found in the git repository. This will automatically install Docker if it is not already installed on the server.

    `./discourse-setup`

4) Enter in the fields prompted by the launcher

    `Hostname for your Discourse? [discourse.example.com]:`  
    `Email address for admin account(s)? [me@example.com,you@example.com]:`  
    `SMTP server address? [smtp.example.com]:`   
    `SMTP port? [587]:`   
    `SMTP user name? [user@example.com]:`   
    `SMTP password? [pa$$word]:`   
    `Let's Encrypt account email? (ENTER to skip) [me@example.com]:`  

    After the launcher completes installation, the site should be available at the hostname entered during the setup process.

5) Complete registration of admin account(s) whose emails were entered into the launcher.   

    This can be done by either clicking on the blue "Register" button, or by navigating to **HOSTNAME/finish-installation/register**, where HOSTNAME is the hostname for your Discourse as entered during the setup.  

    You will be shown a page to enter the admin user's email and password. Enter the information into the corresponding fields and click the blue "Register" button again.  

    A verification link will have been sent to the user's email. After clicking on the link, the admin account will be verified and the user will be able to modify the site.

    Admin accounts can also be created using the following commands run in the `/var/discourse` directory  

    `./launcher enter app`  
    `rake admin:create`  
    
    You will be prompted to enter the email address and password of the new admin account. This method does not require a verification link to be sent to the user.

## Customizing Discourse using Admin Account

After an admin account has been created, most of the customization of the site can be done through the Admin menu. The admin menu can be found by navigating to **HOSTNAME/admin**, where HOSTNAME is the hostname of your Discourse as entered during the setup. To learn more, you can read the **READ ME FIRST: Admin Quick Start Guide** that should be available to you on your Discourse site or can be read <a href="https://github.com/discourse/discourse/blob/master/docs/ADMIN-QUICK-START-GUIDE.md">here</a>.

To start, customization and finish the setup process for your Discourse site, an admin user should complete the setup wizard. This wizard can be found by navigating to **HOSTNAME/wizard/steps/locale**, where HOSTNAME is the hostname for your Discourse as entered during the setup. This will complete the setup of the site.

## Further Customization using Admin Account

***All of the following can be done using the Admin menu:***

1) Change site logo and favicon  
    This can be done using the setup wizard, or by navigating to the Settings tab of the Admin menu.

2) <a href="https://meta.discourse.org/t/beginners-guide-to-using-discourse-themes/91966">Change site theme/color scheme</a>  
    The site theme can be changed by navigating to the "Customize" tab of the Admin menu. This should automatically open up the "Themes" sub-tab where a new theme can be chosen.

3) <a href="https://meta.discourse.org/t/configuring-google-login-for-discourse/15858">Add Google login</a>  
    _This can only be done online and does not work locally_  

    Go to the <a href="https://console.developers.google.com/">Google Developers</a> site and set up a new Project. This involves entering the hostname of your Discourse site. After you set up the new project, go to the Discourse site settings, check "Enable Google OAuth2 logins," and fill in your Google OAuth2 client id and Google OAuth2 client secret for your project.


4) <a href="https://meta.discourse.org/t/embedding-discourse-comments-via-javascript/31963">Embed Discourse in Documentation site</a>  
    _This can only be done online and does not work locally_  

    Navigate to the "Embedding" sub-tab of the "Customize" tab of the Admin menu. Here, you will be able to create a new embeddable host. After filling in the information about the host, you will be outputted HTML and Javascript code to place into your site to embed the Discourse comments. Copy the code into your site, where you would like the comments to appear. Make sure to add the host page's full URL to the embedded code. 

    This will show the comments on the host page, but adding new comments will require making an account through the embedded Discourse site and then using the Discourse site to post the new comments. Each page will get its own Discourse topic where user will comment.
    

    


