# Admin Manual

## Backup

There are several ways to backup your PEPS data, including using rsync.

## PEPS Update

Run `make update` to update the PEPS containers to the latest version. Your data is naturally untouched.

## Power Users

You can open a mongo session to directly connect to the PEPS database backend by typing:

```sh
docker exec -i -t peps_mongod mongo
```