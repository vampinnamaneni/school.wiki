## Version
Below are version of docker that i am currently using, you can use the version that the available latest   

**Docker version** 19.03.8, build afacb8b  

**docker-compose version** 1.25.5, build 8a1c60f6  

## Instructions

docker-compose will start 3 container once you execute [docker-compose.yml](https://github.com/karthiksurabathula/school/blob/master/docker-compose.yml) file, but before that below are few configurations that needs to be changed.

 volumes:  
      - **E:/kube/school/mysql**:/var/lib/mysql


E:/kube/school/mysql is the path in my system, that needs to be changed to a folder which is present in host system, if you are using Docker desktop path needs to be added to **Resources**->**File sharing**

Go ahead with the change across all the three locations for 3 container mentioned in docker-compose file.

Once changes are done, use the below command to start the application as the data is persisted in the paths that are changed earlier you can use the application similar to standalone application deployment.

**docker-compose up**

Once you run above command, docker images will be pulled from docker hub to your local computer and application will start.

Application is accessible in below url  

http://localhost:8080/ or http://**host ip address**:8080/

Instructions on application setup and login details - [Application Guide](https://github.com/karthiksurabathula/school/wiki/Application-guide)