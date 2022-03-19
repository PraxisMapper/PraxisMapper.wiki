
# NET and Prereqs
`sudo yum install gcc-c++ git`

`wget https://download.visualstudio.microsoft.com/download/pr/93dd8d1e-f2af-45b1-8e86-9b8c3d58f4d2/b3fc3ef9da1db691043387fcb56f4d6f/dotnet-sdk-6.0.102-linux-arm64.tar.gz`

`mkdir /dotnet`

`tar -xf dotnet-sdk-6.0.102-linux-arm64.tar.gz -C dotnet`

`wget https://github.com/unicode-org/icu/releases/download/release-68-1/icu4c-68_1-src.tgz`

`mkdir icubuild`

`cd icubuild`

`tar -xzf ../icu4c-68_1-src.tgz`

`cd icu/source`

`mkdir /libicu`

`./configure --prefix=/libicu`

`make`

`make install`

`rm -rf icubuild`

`cd ~`

`cd dotnet`

`dotnet nuget add source https://www.myget.org/F/sixlabors/api/v3/index.json`


# MariaDB setup
`curl -LsS -O https://downloads.mariadb.com/MariaDB/mariadb_repo_setup`

`sudo bash mariadb_repo_setup --os-type=rhel --os-version=7 --mariadb-server-version=10.6`

`sudo yum install MariaDB-server MariaDB-client`

`sudo systemctl enable --now mariadb`

`sudo mariadb-secure-installation`

`mariadb -u root -p`


# Certbot install

`sudo wget -r --no-parent -A 'epel-release-*.rpm' https://dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/`

`sudo rpm -Uvh dl.fedoraproject.org/pub/epel/7/x86_64/Packages/e/epel-release-*.rpm`

`sudo yum-config-manager --enable epel*`

`sudo amazon-linux-extras install epel -y`

`sudo yum install -y certbot python2-certbot-apache`

`sudo certbot`


# Reformat cert data for Kestrel
`cd ~`

`mkdir kestrelcert`

`sudo cp /etc/letsencrypt/live/UrlHere.org/cert.pem kestrelcert/cert.pem`

`sudo cp /etc/letsencrypt/live/UrlHere.org/privkey.pem kestrelcert/privkey.pem`

`sudo openssl pkcs12 -inkey privkey.pem -in cert.pem -export -out urlcert.pfx`


# Compile PraxisMapper
`git clone https://github.com/drakewill-CRL/PraxisMapper.git PraxisMapper`

`cd PraxisMapper`

`git pull origin master`

`dotnet build -c Release`

`mkdir /PraxisMapper

`cp PraxisMapper/PraxisMapper/bin/Release/net6.0/* /PraxisMapper


# add these to .bash_profile or /etc/profile

`PATH=$PATH:/dotnet`

`export PATH DOTNET_ROOT=/dotnet`

`export DOTNET_ROOT`

`LD_LIBRARY_PATH=/libicu/lib`

`export LD_LIBRARY_PATH`

# Start or stop the server, check on status

`sudo cp praxismapper.service /etc/systemd/system/ `

`sudo systemctl daemon-reload`

`sudo systemctl enable praxismapper.service`

`sudo systemctl start praxismapper.service`

`sudo systemctl stop praxismapper.service`

`sudo systemctl disable praxismapper.service`

`sudo systemctl status praxismapper.service`

`journalctl -e -u praxismapper.service`