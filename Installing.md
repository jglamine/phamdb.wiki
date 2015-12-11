# Windows and Mac OSX

PhamDB is distributed as a Docker image which runs on Linux. It was originally designed to run on a server shared between several researchers, but it's easy to set it up on your own laptop or desktop. Windows and OSX are supported through Kitematic, a tool for managing docker containers on Windows and Mac.

## How to Install

#### 1. <a href="https://www.docker.com/docker-toolbox">Download and install the Docker Toolbox</a>

#### 2. Once the Docker Toolbox is installed, launch Kitematic

#### 3. Wait for Kitematic to finish it's initial setup
![](https://github.com/jglamine/phamdb/blob/master/img/installing-kitematic.png)

#### 4. If prompted to 'Connect to Dockerhub', click "SKIP FOR NOW"
![](https://github.com/jglamine/phamdb/blob/master/img/login-docker-hub.jpg)

#### 5. Once Kitematic loads, search for 'PhamDB'
![](https://github.com/jglamine/phamdb/blob/master/img/search-phamdb.png)

#### 6. Click 'CREATE'

#### 7. Wait for Kitematic to download and start PhamDB
![](https://github.com/jglamine/phamdb/blob/master/img/kitematic-download-phamdb.png)

#### 8. PhamDB is now running. Click the arrow next to "WEB PREVIEW" to open the PhamDB web interface in your browser
![](https://github.com/jglamine/phamdb/blob/master/img/kitematic-launch-web.png)

#### 9. Congratulations, PhamDB is set up and ready to be used!

## Next steps
Head over to <a href="">Using PhamDB</a> to learn about the available features.

# Linux

PhamDB is distributed as a Docker image. It is designed to be installed on a server, but can also be used locally.

## Command Line Installation

Use the following commands to download and run PhamDB:

Download the image:

    docker pull jglamine/phamdb:latest

Create a directory to store the database in:

    mkdir /home/<username>/phamdb

Run the server as a daemon, set to start automatically when the server starts.

    docker run -d --restart=always -p=80:80 -v /home/<username>/phamdb:/dockerdata jglamine/phamdb:latest

You can now use PhamDB by visiting your server's IP address with a web browser.

## Next steps
Head over to <a href="https://github.com/jglamine/phamdb/wiki/Using-PhamDB">Using PhamDB</a> to learn about the available features.