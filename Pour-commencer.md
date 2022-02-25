## Prérequis

* Installer [Git](https://git-scm.com/downloads)
* Installer : 
  * soit [Hugo](https://gohugo.io/getting-started/installing/)
  * soit [Docker](https://docs.docker.com/get-docker/) 

## Récupérer le site web et son thème

`git clone --recurse-submodules https://github.com/darktable-fr/darktable-fr.git`

## Démarrer le site en local
### Soit avec Hugo
```bash
cd darktable-fr
hugo serve -D
```
Dans votre navigateur internet, aller à l'adresse http://localhost:1313/

### Soit avec Docker
```bash
cd darktable-fr
docker build -t darktable-fr:latest .
docker run -d -p 8080:80 darktable-fr:latest
```
Dans votre navigateur internet, aller à l'adresse http://localhost:8080/