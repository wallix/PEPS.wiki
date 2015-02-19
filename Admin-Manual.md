# Admin Manual

In this section, we cover all aspects of administration within a running PEPS server. All details about how to operate the server itself are detailed in the next section.

## Create users and teams

### Create users via bulk upload

To create multiple users, hit on the Settings icon in the Topbar menu, then hit on Bulk upload link in the sidebar menu. You can quickly add multiple users using the Bulk upload field.

![peps-bulk-import-view](https://cloud.githubusercontent.com/assets/817369/6227219/16b3e62e-b69d-11e4-875c-3ec07ba9094d.png)

### Add a single user

To create a single user, hit on the People icon in the Topbar menu, then hit on the Users link in the sidebar menu. Click the New user button to view the form. Enter user name, email and password to create a new user account.

![peps-user-create-view-001](https://cloud.githubusercontent.com/assets/817369/6230463/4b3a3344-b6c0-11e4-965c-650441a13e0a.png)

### Create teams

Note that if you add users with team options in the Bulk upload field, they will be automatically created and added to the teams list.

To create a new team, hit the People icon in the Topbar menu, click on the Teams link in the Sidebar menu and then hit "New team" button in the Sidebar. Fill in the form fileds to create a new team.

![peps-team-create-view-001](https://cloud.githubusercontent.com/assets/817369/6233383/af07652e-b6d2-11e4-8815-8f06ebd99540.png)

Once a team is created, you can edit it or create a child team which will be displayed in the treeview.

To view a list of team members, hit a Users submenu button situated right under Topbar. Then you can view and edit teams members profiles.

![peps-team-users-view-002](https://cloud.githubusercontent.com/assets/817369/6229806/b8ecde38-b6ba-11e4-95b1-d2981355bd9d.png)

## Classification

Classes are used to protect communications. 
By default, five classes are automatically created: 
- *open* for external communications, 
- *internal* for internal communications, 
- *encrypted* for secure communications.  
- *notify*
- *attached*

Note that team classes are automatically created if you create users with teams options via Bulk upload.
To create a new class, hit the Settings icon in the Topbar menu, then hit Classification in the Sidebar menu and hit "New class" button. 

Name your class. Description field is optional. 
Choose "Not protected" if the class will be used for external communication and choose if you allow or disallow internet diffusion. 
Choose "Restricted diffusion" if you tend to use this class for internal communication. You can associate this class to a particular team and choose to use encryption.

![peps-class-create-view-001](https://cloud.githubusercontent.com/assets/817369/6231758/ef504fde-b6c7-11e4-8dc9-7187d8755a17.png)

Once created, you can change class propeties by clicking on the class in the classes list to view.

![peps-class-edit-view](https://cloud.githubusercontent.com/assets/817369/6233096/f2b866d0-b6d0-11e4-8d1c-8532116796d6.png)

You can also create Filters and view users who are using this class in the messages.

![peps-class-users-view-001](https://cloud.githubusercontent.com/assets/817369/6232626/9913e7ce-b6cd-11e4-9113-77f2f4c8a13f.png)

## Change user properties

To change users properties hit the People icon in the Topbar menu, then hit Users in the Sidebar menu. You can scroll throught the Users list, then select a user and view or edit his properties. You can update user level, add or remove team membership, and provide with extra admin or super admin powers via Edit form.

You can also block this user, change his/her password or delete user using top right buttons.

![peps-users-view-001](https://cloud.githubusercontent.com/assets/817369/6227038/2e865c98-b69b-11e4-9d2a-5dc33df4b53d.png)

## Advanced features

# Operation Manual

This manual details how to operate the PEPS server which is conveniently packages using 5 Docker containers that are meant to be run on a single host or virtual machine:

- The PEPS server itself, a [Node.js](http://nodejs.org/) application
- [MongoDB](http://mongodb.org/) which is the main database
- [Solr](http://lucene.apache.org/solr/) for search
- [Haraka](https://haraka.github.io/) for inboud and outbound SMTP servers (running on two containers)

## Setup

### SMTP

By default, the SMTP services (both inbound and outbound) use the same TLS certificate as the HTTPS server.

Test that your SMTP service is properly configured with tools such as [MXToolBox](http://mxtoolbox.com/diagnostic.aspx).

## Backup

There are several ways to backup your PEPS data, including using rsync directly at the host running the containers. However, to ensure data integrity, we can use first `mongodump` to generate a fixed backup:

```sh
# Backup of raw data (content, files)
docker exec -it peps_mongod mongodump -h HOST -d rawdata --out /data/backup/BACKUPNAME
# Backup of metadata
docker exec -it peps_mongod mongodump -h HOST -d webmail --out /data/backup/BACKUPNAME
```

## PEPS Update

Run `make update` to update the PEPS containers to the latest version. Your data is naturally untouched.
In case the database schema evolves between versions, you should be notified of the changes to allow you to migrate data before applying the update.

## Power Users

You can open a mongo session to directly connect to the PEPS database backend by typing:

```sh
docker exec -it peps_mongod mongo
```

## Scaling
