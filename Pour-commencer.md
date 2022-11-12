## Prérequis

* Installer [Git](https://git-scm.com/downloads)
* Installer : 
  * soit [Hugo](https://gohugo.io/getting-started/installing/) et [Node.js v16](https://nodejs.org/en/download/)
  * soit [Docker](https://docs.docker.com/get-docker/) 

## Récupérer le site web et son thème
Créer un [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) du projet sur votre compte utilisateur Github et ensuite le récupérer comme ceci :
```bash
git clone --recurse-submodules https://github.com/MON_COMPTE_GITHUB/darktable-fr.git
```

## Démarrer le site en local
### Soit avec Hugo
```bash
cd darktable-fr
hugo mod npm pack
npm install
hugo server -D
```
Dans votre navigateur internet, aller à l'adresse http://localhost:1313/

### Soit avec Docker
```bash
cd darktable-fr
docker build -t darktable-fr:latest .
docker run -d -p 8080:80 darktable-fr:latest
```
Dans votre navigateur internet, aller à l'adresse http://localhost:8080/