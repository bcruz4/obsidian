```
sudo apt-get update && upgrade -y
sudo apt-get install curl
```

Paso 1 - Install node
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm list-remote
nvm install v18.20.4
```

Paso 2 - Install yarn
```
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
sudo apt update && sudo apt install yarn
yarn --version
```

Paso 3 - Install dspace frontend
```
wget -c https://github.com/DSpace/dspace-angular/archive/refs/tags/dspace-8.0.tar.gz
tar zxvf dspace-8.0.tar.gz
mv dspace-angular-dspace-8.0 dspace-8-angular
cd dspace-8-angular/
yarn install
```
Paso 4 - Configure dspace user and directory
```
sudo su
sudo useradd -m dspace
sudo passwd dspace #pass: S1st3m4s-2025
sudo mkdir /dspace
sudo chown dspace /dspace
```
Paso 5 - Start Yarn in OPT
```
sudo cp -r dspace-8-angular /opt/
sudo chown dspace:dspace -R /opt/dspace-8-angular
cd /opt/dspace-8-angular	
sudo yarn start
```
Opcional: vuelve a instalar nvm
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm list-remote
nvm install v18.20.4
```

>#Accesos
> admin: dspacedemo+admin@gmail.com
> pass: dspace
> 