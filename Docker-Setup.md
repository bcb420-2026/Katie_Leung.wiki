Issue using command line: 
`BCB420 katherineleung$ docker run -e PASSWORD=changeit \
>             -v "$(pwd)":/home/rstudio/projects \
>             -p 8787:8787 \
>             risserlin/bcb420-base-image:winter2026-arm64
Cannot connect to the Docker daemon at unix:///Users/katherineleung/.docker/run/docker.sock. Is the docker daemon running?`
