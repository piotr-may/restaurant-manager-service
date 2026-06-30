# restaurance-manager-service
This is a repo for backend of restaurance manager

## Goals of this project
The main goal of this project is to create api service in spring with all features neccesary for restaurant manager app.

## Features

### Secure authorization
In future also with keycloak.

### CRUD api

### Other stuff

## DB
Data will consist of users, employees, products, dishes, and other data necessary for managing restaurant (or a few of them).
[link] to db schema of photo

### Users
Fields :
email (hased)
phone number (hased)
first and last name (hased)
password (hased)
2fa (future)
preferences (separate table)


### Restaurant
Fields:
name
description
addess
status
opening hours
images (separate table)
menus (st)
employees (st)
products (st)


### Menu
Fields:
name
status (is active)
type (regular, kids, ect)
dished (st)
operating time


### Product
name
type
storing requirements
buying price
recomended quantity
allergens (st)
items (st)


### Product Item
weight
status
expiration date


### Dish
name
price
products quantity (st)
cooking time


### Employee
first name (hashed)
last name (hashed)
email (hashed)
phone number (hashed)
status
position (custom enum)
pay (st in future)
working hours (st in future)


### Future tables
Orders, payments, employees pay and wh, other 

