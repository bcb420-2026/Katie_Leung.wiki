Issue using command line: 
`BCB420 katherineleung$ docker run -e PASSWORD=changeit \
>             -v "$(pwd)":/home/rstudio/projects \
>             -p 8787:8787 \
>             risserlin/bcb420-base-image:winter2026-arm64
Cannot connect to the Docker daemon at unix:///Users/katherineleung/.docker/run/docker.sock. Is the docker daemon running?`

In the app:
<img width="610" height="379" alt="Capture d’écran 2026-02-03 à 13 57 12" src="https://github.com/user-attachments/assets/2898b28b-e23d-4cea-8d1d-6a12c8d97972" />


Once the image has been run, individual containers will show up under the "Containers" tab on the left. 

## Notes on using command line Github: 
* must `git init` before doing anything
* to save/push changes: `git commit -m "Descriptive commit message"`
* Use `git pull` to merge changes from github to local branch 
* Then `git push origin main`