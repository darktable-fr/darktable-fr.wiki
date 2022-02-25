Les pages sont à la racine du répertoire `content`. 

Les articles sont rangés dans `content/posts/aaaa/mm/titre-de-l-article/` où `aaaa` est l'année, `mm` est le mois et chaque article a son propre répertoire.

Il existe plusieurs manières de réaliser un ajout ou une modification :
* Soit directement [avec l'interface Github](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
* Soit avec un simple éditeur de texte (Vim, nano, gedit, notepad++,...)
* Soit avec un IDE comme [VSCodium](https://vscodium.com/), [Atom](https://atom.io/) ou encore [IntelliJ CE](https://www.jetbrains.com/idea/download/#section=windows)
## Ajouter ou Modifier une page ou un article
**AVANT DE COMMENCER VOTRE MODIFICATION**, récupérez les dernières modifications qui ont été faites sur notre projet
* Soit via l'interface Github

![](https://github.com/darktable-fr/darktable-fr/raw/489a905bc169eee4e5788f7742715ab3fbf86379/static/images/2022-02-25%2010_59_09-Window.png)

* Soit via [git fetch](https://docs.github.com/en/get-started/using-git/getting-changes-from-a-remote-repository#fetching-changes-from-a-remote-repository)

Le principe reste le même, lorsque votre travail est terminé, sauvegardé et testé localement, vous devez : 
* Commiter cette modification localement : `git commit -a -m "J'explique ce que j'ai modifié"`
* Pusher cette modification sur votre Github : `git push`

La dernière étape consiste à ouvrir un [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) pour fusionner votre modification avec notre projet

### Ajouter un nouvel article si vous utilisez Hugo
la commande `hugo` permet de créer un article en utilisant notre modèle prédéfini. Veuillez faire attention de bien respecter la sous arborescence année, mois, répertoire d'article
```bash
hugo new posts/2021/12/mon-premier-article/ma-news-super-cool.md
```

## Illustrer votre article avec des images
Chaque répertoire d'article peut contenir un répertoire `images` qui contiendra toutes les images de l'article
```text
darktable-fr
|--content
   |--posts
      |--2021
         |--12
            |--mon-premier-article
            |  |--ma-news-super-cool.md
            |  |--images
            |     |--image1.jpg
            |     |--image2.jpg
            |     |--image3.jpg
```

## Ajouter une vignette à votre article dans la liste de tous les articles
Au même niveau que votre article, vous pouvez ajouter une image nommée `feature.jpg` et celle-ci apparaitra comme vignette de votre article dans la liste de tous les articles
```text
darktable-fr
|--content
   |--posts
      |--2021
         |--12
            |--mon-premier-article
            |  |--ma-news-super-cool.md
            |  |--feature.jpg
```
