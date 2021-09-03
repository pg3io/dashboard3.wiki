# Schéma
## Collection type:
### Facture
| type | name |
| ---- | ---- |
| Text | ref |
| Text | nom |
| Date | date |
| Media | media |
| Rich text | info |
| Boolean | payer |
## Ged
| type | name |
| ---- | ---- |
| Text | nom |
| Enumeration | type |
| Date | date |
| Media | fichier |
### Entreprise
| type | name |
| ---- | ---- |
| Text | nom |
| Rich text | info |
| Relation-with | entreprise a plusieurs Factures |
| Relation-with | entreprise a plusieurs Geds |
| JSON | tags | ex: ```json[{"tag": "prod"}, {"tag": "sample"}, {"tag": "dev"}, ...]```

> Les tags servent à faire le lien entre les urls du fichier [list.yml](https://github.com/pg3io/crawlurl/blob/master/sources/list.yml) du crawlurl et les Entreprises dans Strapi

### Ajouter au user créé de base par strapi:
| type | name |
| ---- | ---- |
| Rich text | info |
| Relation-with | user a plusieurs Entreprises |
| Boolean | factures |
| Boolean | ged |
| Boolean | activites |
## Single type
### Paramètre
| type | name |
| ---- | ---- |
| Text | title |
| Rich text | home |
| Text | footer |
| Rich Text | login |
| Media | logo |
| Boolean | zammad |
| Boolean | graph |
### Zammad (optionel)

url : URL de votre applicatif Zammad (ex : https://zammad.example.com/)

token : un token pour l'API Zammad, [Permissions nécéssaires](https://github.com/pg3io/dashboard3/wiki/Permissions-Zammad)

| type | name |
| ---- | ---- |
| Text | token |
| Text | url |
### Crawlurl (optionel)
Dashboard3 peut être relié au projet [crawlurl](https://github.com/pg3io/crawlurl) et faire un rendu des données dans un graph. Pour cela le parametre Boolean "graph' doit être à true et le Single Type ci dessous doit être rempli.

| type | name |
| ---- | ---- |
| Text | url |
| Text | token |
| Text | org |
| Text | bucket |
