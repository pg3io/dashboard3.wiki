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
### Entreprise
| type | name |
| ---- | ---- |
| Text | nom |
| Rich text | info |
| Relation-with | entreprise a plusieurs Factures |
### Ajouter au user créé de base par strapi:
| type | name |
| ---- | ---- |
| Rich text | info |
| Relation-with | user a plusieurs Entreprises |
## Single type
### Paramètre
| type | name |
| ---- | ---- |
| Text | title |
| Rich text | home |
| Text | footer |