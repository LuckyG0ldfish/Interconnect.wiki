Welcome to the Interconnect wiki!



starting with docker 

docker run --name repo alpine/git clone https://github.com/docker/getting-started.git

cd getting-started

docker build -t docker101tutorial . 

docker run -d -p 80:80 \ --name docker-tutorial docker101tutorial 

docker tag projectname username/projectname

docker push username/projectname