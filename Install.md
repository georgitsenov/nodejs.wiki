#### INSTALL ####
1. Build the Docker application image:  
1.1 Download the Dockerfile file from the repository.  
1.2 Run the following command in the directory where Dockerfile is:  
`docker build -t georgitsenov/nodejs https://github.com/georgitsenov/nodejs.git`  

2) Bring up containers, needed for the app:  
2.1) Download the docker-compose.yml file from the repository.  
2.2) Run the following command in the directory where docker-compose.yml is:  
`docker-compose up`  

3) Access the app:  
Hit http://localhost from your host computer.  