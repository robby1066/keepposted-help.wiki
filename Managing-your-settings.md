The settings section in Keep Posted is where you configure the defaults and basic settings for you and your team. 

Depending on your level of access, the settings area may contain different things. 

## Profile Settings
A team member's profile settings contain information that applies to a specific user.

![Profile Settings Page](images/profile-settings.png)

**Note: ** For a user to update their profile information, they will need to enter their current password as a security measure.

### Profile information and how it is used
| Information | How it's used |
| --- | ----------- |
| Email address | Sending invitations to collaborate, Logins, Password resets |
| First name / Last name | Message information, Sending invitations to collaborate, General personalization |
| Image | If available, message clip title cards make use of the image of the team member featured in that clip |
| Password | Logins, Verifying identity |
| Access Level | Allows a user to create new messages—See [Users](https://github.com/robby1066/keepposted-roadmap/wiki/Managing-your-settings#users) below for more information |

### Updating profile information from Slack
If your [account is linked to your organization's Slack workspace](https://github.com/robby1066/keepposted-roadmap/wiki/Managing-your-settings#apps), a user can update their profile information by clicking the "Update profile info from Slack" link at the top of their profile settings page. This will update their `First name`, `Last name`, `Email`, and `User image` fields based on the information that is available in Slack.

### Who can access?
Everyone can access and edit their own profile information. Administrators or account owners can update parts of other team member's profile information.

## Account Settings
Account settings contain information and configuration settings that apply to the entire account. Some settings can have serious consequences if changed, so care should be taken when changing these settings.

### Account information and how it is used
| Information | How it's used |
| --- | ----------- |
| Organization name | Sending invitations, Meta-data on messages |
| Subdomain | This is used in the URL for the account. Creating messages and viewing messages both use the `subdomain` value—**This field should not be changed lightly** |
| Title Image Theme | This affects how your clip titles will look. There are several options to choose from. |
| Message Background Image | This _optional_ image will stretch across the background of the page your messages are displayed on.  |

### Who can access?
Team members with administrator rights can access the account settings.

## Billing Settings
While Keep Posted is in an exploratory alpha stage, there are no billing settings to manage.

## Users
Users contains records of the team members that an administrator or owner has invited to join the account.

### Editing a user
To edit an existing user _(assuming you have proper access rights)_, find their name in the `Users` list and click the `Edit` button. 

You can update a user's: 
- `Email`
- `First name`
- `Last name`
- `User image`
- ability to create new messages

If you would like to delete a user from your account, you can do that from this screen as well. Deleting a user takes the following actions:
- The user will no longer be able to log in unless you invite them again
- All messages created by the user will be deleted
- Clips assigned to the user by other users will be deleted—note that this does not affect the final output of messages that have already been built

### Inviting a new user

1. From the main list of users, click the `Invite someone` button.
2. Enter their `First name`, `Last name`, and `Email`
3. Click `Send an invitation`
4. The user will be invited and prompted to choose a password and complete their profile information.

**Note: ** You may also invite users directly while creating a message.

## Topics
Topics represent areas of interest that are relevant to your organization. They are used for message suggestions and feedback prompts.

**Note: ** Topics were originally a core part of the Keep Posted message creation experience. As Keep Posted has evolved, they've come to play a smaller role, and they may be reworked or removed in the future.

## Apps
Keep Posted can be linked to your organization's Slack workspace, and likely to other applications in the future. The connection and integration settings can be managed here.