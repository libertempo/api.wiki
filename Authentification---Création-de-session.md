L'authentification s'appuie sur la méthode « Basic Access Authentication ». Autrement dit, lorsque vous voulez ouvrir une session sur l'API, vous devez ajouter le header suivant aux habituels : 
```
Authorization: Basic {base64(utilisateur:mot_de_passe)}
```
vers l'url `api.{nom_de_domaine_libertempo}/authentification`

NB : il est nécessaire d'avoir un compte sur le logiciel.

Si les informations transmises ne correspondent à aucun utilisateur, l'API retourne une 404. Sinon, la section « data » de la réponse vous délivre le token utilisateur à utiliser pour toutes les requêtes suivantes.


Voir [documentation](https://en.wikipedia.org/wiki/Basic_access_authentication).