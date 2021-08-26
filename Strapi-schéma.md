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
| Text | id du table grafana |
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
| Text | grafana_url |
| Boolean | zammad |
| Boolean | grafana |
### Zammad (optionel)

url : URL de votre applicatif Zammad (ex : https://zammad.example.com/)

token : un token pour l'API Zammad, [Permissions nécéssaires](https://github.com/pg3io/dashboard3/wiki/Permissions-Zammad)

| type | name |
| ---- | ---- |
| Text | token |
| Text | url |