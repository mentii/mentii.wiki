WOW i hate this markdown, jon plz fix

So from a fresh install of Ubuntu, this appears to be what is required to get mentii setup for local development (as of 12/30/2016).

1. Clone the mentii and LocalDB repos (I put it in ~/git)  
⋅⋅* `git clone https://github.com/mentii/mentii.git
git clone https://github.com/mentii/LocalDB.git`

2. Install Java, if you don't have it

sudo apt-get install default-jdk

3. Install pip/virtualenv

sudo apt-get install python-pip python-dev build-essential
sudo pip install --upgrade pip
sudo pip install --upgrade virtualenv

4. Install awscli

sudo pip install --upgrade awscli

5. Install npm and nodejs (I don't think this is the latest version of nodejs, but it works)

sudo apt-get install nodejs npm

6. Add aws config

mkdir ~/.aws
physically add config info into ~/.aws/config

7. Add mentii config

sudo mkdir /config
physically add config info into /config/prodConfig.ini

8. Symlink nodejs to node... idk why

sudo ln -s /usr/bin/nodejs /usr/bin/node