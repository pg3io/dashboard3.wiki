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
### Zammad
Cette partie est optionelle et concerne le helpdesk Zammad
url : URL de votre applicatif Zammad (ex : https://zammad.example.com/)
token : un token pour l'API Zammad, les permissions nécéssaires sont listés [ici](https://github.com/pg3io/dashboard3/wiki/Permissions-Zammad)
| type | name |
| ---- | ---- |
| Text | token |
| Text | url |