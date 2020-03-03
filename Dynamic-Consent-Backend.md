# What is the Dynamic Consent Backend?
The Dynamic Consent backend is an API layer for a database housing basic user information and the DUO codes they have consented for.

# Technical Details
It is a Python `FastAPI` application being served by `Uvicorn` that uses GraphQL rather than REST and MongoDB.

## Models
### User
Simple, just has basic things like first name, last name, dob, email etc
Also has three lists of consents, one for organisations (commercial, research, etc), one for purpose (DUO codes) and one for HPO. If it's in a user's list, they've flipped the consent switch to yes for it.

## Mutations
### Create User
Self explanatory
### Edit User
Ditto
### Delete User
Ditto
### Add/Revoke Consent Orgs
Add or remove a list of organisation types to a user's `consent_orgs` list
### Add/Revoke Consent Purposes
Add or remove a list of DUO codes to a user's `consent_purposes` list
### Add/Revoke Consent HPO
Add or remove a list of HPO terms to a user's `consent_HPOs` list
### Add counter
Adds a "counter".

MongoDB assigns randomised strings for user IDs which was not ideal, hence I added a counter that tracks what ID the next created user should have. This only needs to be initialised once, to `1` and then not touched.

## Queries
### Users
Given a list of organisation types, DUO codes, and HPO terms, return all users that have matching consents.
### User
Given a first name, last name, and date of birth, return a specific user.

## Installation
Due to its platform agnostic dependencies, this will run on Windows/MacOS/Linux and all three have been tested.
### MongoDB
Since this uses MongoDB for its databasing, please refer to the MongoDB [documentation](https://docs.mongodb.com/manual/installation/) to install it for your particular system.
### Dynamic Consent Backend
The project virtual environment is managed with [pipenv](https://pipenv-fork.readthedocs.io/en/latest/). Any sufficiently modern (3.5+) version of Python should work, but it will complain if you are not using Python 3.7.

Once you have installed pipenv, navigate to the root of the repo and run:

`pipenv shell`

This will create the virtual environment using the Pipfile. Once it has been successfully created, either run:

`pipenv install`

or

`pipenv install --dev`

depending on if you wish to just run the prototype, or wish to develop it further. The development packages are simply linters and formatters and not strictly necessary.

## Usage
This is simply a database with an API layer and comes with a `uvicorn` server, so all that needs to be done is:
1. Make sure your instance of MongoDB is running,
2. Run `uvicorn dynamic_consent_backend.main:app` from the root of the repo, and
3. Navigate to `127.0.0.1:8000` and execute the `addCounter` mutation with a counter of `1`

### Changing port
It should run on port 8000 as the rest of the code assumes that usage and it's hardcoded in many places, but it is possible through the `--port` argument, and a find/replace of 8000.
