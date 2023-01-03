Welcome to the Linux-setup wiki!

The script is documented here:

A set of variables are created at the start of the script.
default_config is the name of the file in the current directory which is copied to installed config first time only.
installed_config is the name of the file in the current directory which contains the working config (it is updated each time the setup is run)
install_log is the name of the file in the current directory which logs the output from the setup functions.
admin_user is the UNIX user name that is used as adminstrator on the server instead of root (which should only be used through direct console)

It will echo out the current host name of the server

It will ask for the first domain to be installed as a vhost

It will ask for the password of the UNIX admin user.

It will then include the utility script from the same folder that the setup script resides in

It will then read the $installed_config line by line

If the function_name is set to 'Y' it will execute that function and then update the config file to DONE.


