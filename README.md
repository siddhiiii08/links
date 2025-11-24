# links
#HONEYPOT
wget https://downloads.source.forge.net/project/pentbox18realised/pentbox-1.8.tar.gz
tar xvfz pentbox-1.8
cd pentbox-1.8
./pentbox.rb

#TRIVY
https://github.com/aquasecurity/trivy/releases/latest/
sudo apt install trivy
sudo trivy image python:3.4-alpine
sudo trivy image --severity HIGH python:3.4-alpine

#REVERSE ENGINEERING
sudo apt-get upgrade
sudo apt install binutils
cd Downloads
ls
wget https://raw.githubusercontent.com/iBotPeaches/Apktool/master/scripts/linux/apktool
wget https://bitbucket.org/iBotPeaches/apktool/downloads/apktool_2.12.1.jar
ls
mv apktool_2.12.0.jar apktool.jar
sudo mv apktool apktool.jar /usr/local/bin
chmod +x *
cd Downloads
chmod 
apktool d -f


