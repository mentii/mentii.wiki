So from a fresh install of Ubuntu, this appears to be what is required to get mentii setup for local development (as of 12/30/2016).

1. Clone the mentii and LocalDB repos (_I put it in ~/git_)<br/>
`git clone https://github.com/mentii/mentii.git`<br/>
`git clone https://github.com/mentii/LocalDB.git`

2. Install Java, if you don't have it<br/>
`sudo apt-get install default-jdk`

3. Install pip/virtualenv<br/>
`sudo apt-get install python-pip python-dev build-essential`<br/>
`sudo pip install --upgrade pip`<br/>
`sudo pip install --upgrade virtualenv`

4. Install awscli<br/>
`sudo pip install --upgrade awscli`

5. Install npm and nodejs (I don't think this is the latest version of nodejs, but it works)<br/>
`sudo apt-get install nodejs npm`

6. Add aws config<br/>
`mkdir ~/.aws`<br/>
physically add config info into _~/.aws/config_

7. Add mentii config<br/>
`sudo mkdir /config`<br/>
physically add config info into _/config/prodConfig.ini_

8. Symlink nodejs to node... idk why<br/>
`sudo ln -s /usr/bin/nodejs /usr/bin/node`