# Demande du client
## D'après la maquette du client, il veut pourvoir afficher ses pizzas avec les informations suivantes:

`Image de la pizza` Il peut en mettre une, mais il n'est pas obligé

`Le nom de la pizza`

`Le Prix`

`Les ingrédients` Il veut que les ingrédients soient sépares des pizzas, deux entités différentes

## Types de routes
### Pizzas
- GET /pizzas `Affiche toutes les pizzas`
- GET /pizzas/:id
- POST /pizzas `Ajoute une Pizza`
- PUT /pizzas/:id `Mets-à-jour la pizza`
- DELETE /pizzas/:id `Supprime la pizza`
- PATCH /pizzas 


### Ingredients
- GET /ingredients
- POST /ingredients
- DELETE /ingredients/:id