## Build and test locally

docker build -t html-node .

docker run -d -p 8080:80 <imagename>

docker run -d --rm --name node-dep -p 80:80 node-dep-example

## Push to docker hub

docker tag html-node:latest lokeshp797/node-example-1

docker push lokeshp797/node-example-1

or

docker buildx build --platform linux/amd64 -t lokeshp797/node-example-1:latest --push .

## Connect to Ec2 instance

chmod 400 "devops-test.pem"

ssh -i "devops-test.pem" ec2-user@ec2-54-176-51-206.us-west-1.compute.amazonaws.com

sudo dnf update -y
sudo dnf install -y docker
sudo systemctl enable docker

## install docker on ec2 instance

sudo usermod -aG docker $USER
newgrp docker

docker run -d --rm -p 80:80 lokeshp797/node-example-1

## changes to instance

Instance should be in running state
Add Http port 80 and anywhere

Now should be able to access the webpage
