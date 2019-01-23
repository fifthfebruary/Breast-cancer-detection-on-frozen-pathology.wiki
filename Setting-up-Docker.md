# Setting up Docker for Machine Learning

## References. 
1. Docker for Data Science - Set up Docker on Mac
* https://towardsdatascience.com/docker-for-data-science-9c0ce73e8263
* https://hackernoon.com/making-right-things-using-docker-7296cf0f6c6e

2. Process of setting up Docker environment. 
: based on (https://towardsdatascience.com/docker-for-data-science-9c0ce73e8263). 
* Install Docker Desktop for Mac OS.  
* Follow the steps below on command. 
  * $ mkdir docker-data-science
  * $ cd docker-data-science
  * $ touch Dockerfile
* Write Dockerfile according to (https://towardsdatascience.com/docker-for-data-science-9c0ce73e8263)
* Make sure to stop running jupyter notebook
* Run command again following steps below
  * $ docker build -t docker-data-science .
    * This step consumes a bit more time
  * $ docker images
  * $ docker run --name docker-data-science -p 8888:8888 -v "$PWD/notebooks:/opt/notebooks" -d docker-data-science
    * This command makes you able to run container based on our new image
* Go to your local directory where your Dockerfile was created. Then you will see the new sub-directory 'notebooks'. You can see the same one on your jupyter notebook.
  * The sub-directory 'notebooks' is the place where your container is running 
