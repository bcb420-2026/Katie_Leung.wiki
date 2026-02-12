# Running docker through command line: 
```
     docker run -e PASSWORD=changeit \
            -v "$(pwd)":/home/rstudio/projects \
            -p 8787:8787 \
            risserlin/bcb420-base-image:winter2026-arm64
```


Had issues running in command line (possibly problem with the path), so changed to the app:

<img width="610" height="379" alt="Capture d’écran 2026-02-03 à 13 57 12" src="https://github.com/user-attachments/assets/2898b28b-e23d-4cea-8d1d-6a12c8d97972" />


Once the image has been run, individual containers will show up under the "Containers" tab on the left. 

In browser search "localhost:8787", the rstudio interface will appear. 
* username: rstudio
* password: changeit

## Notes on using command line Github: 
* must `git init` before doing anything
* to save/push changes: `git commit -m "Descriptive commit message"`
* No need to run docker run every time, this creates a new container, rather, run `docker start relaxed_feistel` (name of docker)
* Run `docker stop (name of docker)` to stop running the container    
* Use `git pull` to merge changes from github to local branch 
* Then `git push origin main` (more specific than git push)
If ssh: connect to host github.com port 22: Operation timed out
* Push over HTTPS instead:
```
git remote set-url origin https://github.com/bcb420-2026/Katie_Leung.git                                                                                      
git push origin main
```
* This will require github user name and personal access token (PAT) as password (settings -> developper settings -> personal access tokens (select tokens classic) -> check the "repo" box -> generate token)