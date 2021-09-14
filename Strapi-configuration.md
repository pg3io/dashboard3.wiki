Autorisations
---
# Roles - Permissions
## Authenticated
### Application

**Entreprise**
* count
* find
* findone

**Ged**
* count
* find
* findone

**Facture**
* count
* find
* findone

**Parametre**
* find

**Zammad**
* find

**Crawlurl**
* find

### Users-permissions

**auth**
  * callback
  * connect

**user**
  * count
  * find
  * me
  * findone
  * update

**userpermission**
  * searchusers

## Public
### Application

**Parametre**
* find

### Users-permissions
**auth**
  * callback
  * connect

# Configuration
*installer le plugin graphql*
## Settings - Advanced Settings
### Reset password page
Mettre en tant qu'adresse: *l'url du frontend*/password
## Settings - Email Templates
### Reset password
Changer les infos qui seront envoyées par mail.