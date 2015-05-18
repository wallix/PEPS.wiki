# Admin Manual

In this section, we cover all aspects of administration within a running PEPS server. All details about how to operate the server itself are detailed in the next section.

## Create users and teams

### Create users via bulk upload

To create multiple users, hit on the Settings icon in the Topbar menu, then hit on Bulk upload link in the sidebar menu. You can quickly add multiple users using the Bulk upload field.

![peps-admin-bulk-upload-view](https://cloud.githubusercontent.com/assets/817369/7520688/cb73affc-f4e8-11e4-89ec-3aefb0fe186a.png)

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

To change users properties hit the People icon in the Topbar menu, then hit Users in the Sidebar menu. You can scroll through the Users list, then select a user and view or edit his properties. You can update user level, add or remove team membership, and provide with extra admin or super admin powers via Edit form.

You can also block this user, change his/her password or delete user using top right buttons.

![peps-admin-users-view](https://cloud.githubusercontent.com/assets/817369/7517819/771c7cf6-f4d7-11e4-8c8f-5a48aa171532.png)

![peps-admin-users-add-team-view](https://cloud.githubusercontent.com/assets/817369/7517818/770d7eb8-f4d7-11e4-91f3-38e405b2ee5c.png)

## Adding applications

PEPS acts as a platform, to which you can add applications.
For instance, [PEPS Chat](https://github.com/MLstate/PEPS-chat) is a multi-channel chat application that can be added to PEPS.
To create an app, define the address of the server running PEPS Chat. Keys will be created, that you should then specify in PEPS Chat parameters.

![peps-admin-apps-view](https://cloud.githubusercontent.com/assets/817369/7520729/0dd20b6e-f4e9-11e4-9229-9d674b2a9d38.png)
