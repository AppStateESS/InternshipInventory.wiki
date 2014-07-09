# Setup

## phpWebsite

## Internship Inventory

## Themes

## Extra Postgresql Setup
The fuzzy searching features require the [`fuzzystrmatch`](http://www.postgresql.org/docs/9.1/static/fuzzystrmatch.html) module for postgresql.
```
sudo yum install postgresql-contrib
sudo service postgresql restart
psql -d YOUR_DATABASE -f /usr/share/pgsql/contrib/fuzzystrmatch.sql
```