### Generating ssh keys

- Create RSA Key Pair with command prompt(ssh-keygen)
- copy ssh key(cat ~/.ssh/id_rsa.pub)
- Add SSH Key to GitHub.

### Docker Setup

- sudo curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
- sudo chmod +x /usr/local/bin/docker-compose
- docker-compose --version ===> docker-compose version 1.18.0, build 8dd22a9

### GIT Setup
- sudo apt install git
- git --version
- git config --global user.name "Your Name"
- git config --global user.email "youremail@domain.com"

### SSL Certificates
- cert.pem
- key.pem
- tm.dev

### Folder for Project
- mkdir enchanting-travels
- cd enchanting-travels
- mkdir certs
- move all SSL Certificates to certs folder
- Clone & install Docker Project(https://github.com/enchanting/laradock-2) in enchanting-travels
- Clone TM Auth(https://github.com/enchanting/tm-auth) in enchanting-travels
- Clone MDM (https://github.com/enchanting/mdm) in enchanting-travels
 
