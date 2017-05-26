Uses ChoreDB-2 API (https://github.com/ilarinie/node-choredb-2)

# CHOREDB

ChoreDB is a web-app intended for all kinds of communes and other communities to help organize regular chores and keep budget.

# Getting started

First off, you need to register a user account and log in. Once logged in you can either join an existing commune by asking a commune admin to add you (by username) or create a new commune.

Admins can create chores (e.g. washing dishes) that have a priority (how often they should be done) and points (imaginary points awarded by chore difficulty, or whatever metric you'd like to use) to keep the users motivated.

Users can then complete chores in the chores view.

Users can also create and cancel purchases that count to the communes budget view. The budget view lists the sum of every users purchases and the differential from the commune average.

## Telegram integration

Admins can add Telegram notification functionality by adding the communes Telegram channel id to the commune and inviting @KommuBot to the channel. The bot informs the channel of new chores, completions and purchases.

# Installation

If for some reason you'd like to host this project on your own, just clone the repo, npm install and run npm build to make a production optimized build.
