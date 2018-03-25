Feuille de route technique
==========================


## Mise en place de l'authentification unique

### architecture actuelle

L'identification est centralisée pour l'ensemble des modules. Cependant, cela complexifie la modularité future de l'écosystème ADILEOS


### architecture cible
Utilisation du protocole OAuth.
Cela permet d'intégrer d'autres fournisseur d'identité (FranceConnect, Google, etc...).
De plus cela donnerait l'avantage à ADILEOS de proposer cette solution complétement dédiée aux bénéficaires, ce qui lui permettra de proposer ce service à d'autres services et d'assurer une forme de pérennité.

[Plugin serveur](https://github.com/FriendsOfSymfony/FOSOAuthServerBundle.git)
[Plugin  client](https://github.com/knpuniversity/oauth2-client-bundle)
