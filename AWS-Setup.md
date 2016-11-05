# Connect to the EC2 Instance
[AWS SSH Documentation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

To connect to our EC2 instance you will need to do so over SSH. You can follow the instructions above for connecting to the instance and using SCP with the instance. I have made this easier for us though through the scripts provided on slack. If you have lots the scripts just message me and I will send them to you again.

**Important Note: The scripts are expecting the .pem file to be within the same directory as the script. If you change its relative location you will need to edit the scripts too.**

### AWS_Connect.sh
This script will automatically connect you to the instance when executed. You may need to add permissions to the .pem file with `chmod 400 mentii-developer.pem` and execute permission to the script with `chmod 700 AWS_Connect.sh`

### AWS_Deploy.sh
This script will prompt you for the path of the folder or file you would like to copy to the instance. The destination path will be the home directory of our user on the server. This is also where the AWS_Connect.sh script will place you. You may also need to use `chmod 700 AWS_Deploy.sh` before being able to execute.

# Virtual Hosts
| URL  | Server Path | Notes |
| ------------- | ------------- | ------------- |
| [api.mentii.me](http://api.mentii.me)  | /var/www/html/Backend  | Flask Requires Additional Information in<br/>Virtual Host definition in httpd.conf File |
| [app.mentii.me](http://app.mentii.me)  | /var/www/html/Frontend  |  |

### Notes for Backend (api.mentii.me)
There is a deploy.wsgi file that tells apache how to behave with Flask. This may need to be edited to fit our needs as the system grows. The documentation on the Flask setup we have is located [here](http://www.datasciencebytes.com/bytes/2015/02/24/running-a-flask-app-on-aws-ec2/). Changes that were made that do not alight with that documentation are that we are using yum packages `httpd24` and `mod24_wsgi` instead of `apache2` and `mod_wsgi` talked about in the documentation.

# Server Config and Notes
* The web server hosted files path is at `/var/www/html/`. At that location there exists `Frontend/` and `Backend/` directories to host the different parts of the application.
* The httpd.conf file is located at `/etc/httpd/conf/`. This is where changes will need to be made to the apache web server configuration. After making any changes you will need to restart apache using `sudo service httpd restart`.
* The server uses `yum` for package management. Some useful documentation for yum is located [here](http://www.thegeekstuff.com/2011/08/yum-command-examples/).

# Other Documentation to Read
1. [Hosting Multiple Sites using Virtual Hosts](http://brianshim.com/webtricks/host-multiple-sites-amazon-ec2/)
2. [Running a Flask App on EC2](http://www.datasciencebytes.com/bytes/2015/02/24/running-a-flask-app-on-aws-ec2/)
3. [AWS EC2 Linux Documentation - Root](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
4. [Yum Commands](http://www.thegeekstuff.com/2011/08/yum-command-examples/)
5. [AWS SSH Documentation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

___
## TODO
1. Better Documentation on Flask
2. Documentation on How to Create new Virtual Host
3. Script for Deploying directly to `/var/www/html`?