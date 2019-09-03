## Dump creation and loading
	pg_dump tutordb > postgres/dumps/dump.sql
	psql tutordb < postgres/dumps/dump.sql

## In case database is running
### Find pid using port 5432:
	sudo ss -lptn 'sport = :5432'
### Kill process
	sudo kill -9 <pid>
### Restart local postgres
	sudo /etc/init.d/postgresql restart

## Creating docker images
	docker-compose up --build
	docker save -o postgres.tar stramer1/tutor-postgres
	docker save -o spring-api.tar stramer1/tutor-spring-api
	docker save -o frontend.tar stramer1/tutor-frontend

### Show file sizes
	ls -l --block-size=M


## Connecting to the instance
	chmod 700 tutor.pem 
	ssh -i tutor.pem ubuntu@100.68.15.68
	rsync -r -v -e "ssh -i tutor.pem" images/  ubuntu@100.68.15.68:/home/ubuntu/images/ --progress
	rsync -r -v -e "ssh -i tutor.pem" docker-compose.yml  ubuntu@100.68.15.68:/home/ubuntu/images/docker-compose.yml --progress

## Commands to run on the vm
	sudo apt update
	sudo apt upgrade

### Install docker
	sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
	sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
	sudo apt-get install docker-ce docker-ce-cli containerd.io

### Install postgres
	sudo apt install postgresql-client-common
	sudo adduser pedro

### Install docker-compose
	sudo rm /usr/local/bin/docker-compose
	sudo pip uninstall docker-compose
	sudo apt-get -y install python-pip
	sudo pip install docker-compose

### Run docker-compose
	sudo docker-compose up -d

### Connecting to postgres container
	psql -u pedro -h localhost -p 5432 tutordb

## Docker Comands
### Running container
	docker build -t stramer1/tutor-postgres .
	docker run -p 5432:5432 stramer1/tutor-postgres

### Stop container
	sudo docker stop 301aef99c1f3

### List Images
	sudo docker image ls -a

### List Containers (process)
	sudo docker ps

### List Volumes
	sudo docker volume ls

### Delete everything
	sudo docker system prune -a
	sudo docker volume prune

### Delete container
	sudo docker container rm cc3f2ff51cab cd20b396a061