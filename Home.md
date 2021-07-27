# vCard System

## Short description

## Requirements - Software
* Linux/Windows
* Node JS
* MongoDB
* Active Directory

## Windows Active Directory Structure



## How to install
### Clone project by
`git clone https://github.com/iSmartyPRO/vcard.git vcard.example.com`
Enter to the project folder

### Install dependencies
`npm install`

### Copy config.sample.json in config folder to config.json
`cp config/config.sample.json /config/config.json`

### Update config.json with your data


### Create database in MongoDB
Connect to mongodb with auth

`mongosh --port 27017 -u "mongoadmin" -p`

Create database and collection

`
use vcard
db.ADUser.insertOne({'test':'ok'})
db.ADUser.deleteMany({})
`

Create user and assign to MongoDB Database

`
db.createUser({user: 'vcard-user', pwd: 'YourPasswordIsHere', roles: [{role: "readWrite", db:"vcard"}]})
`

## Recommendations