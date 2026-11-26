# jenkins-101

## Using the setip

sudo su
sudo apt update
sudo apt install -y openjdk-21-jre
git clone https://github.com/df-batch2026/jenkins-101.git
sudo mkdir -p /root/jenkins-101/home
cd /root/jenkins-101
sudo wget https://get.jenkins.io/war-stable/latest/jenkins.war
sudo JENKINS_HOME=/root/jenkins-101/home java -jar /root/jenkins-101/jenkins.war --httpPort=8081
