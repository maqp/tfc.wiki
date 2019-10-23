## 12. Commands

TFC is controlled by entering commands into the message entry window of the Transmitter Program.

### /about
Display links to the project's homepage and documentation.


### /add
Initialize the 'add new contact wizard' and key exchange with new/existing contact.


### /cf
Cancel queued files to the active contact/group. (Works only during traffic masking.)


### /cm
Cancel queued messages to the active contact/group.


### /clear, '  '
Clear TFC's screen on all three computers. (Excludes Networked Computer when traffic masking is enabled.)


### /cmd, '//'
Switch Receiver Program's window to one that shows the command history.


### /connect
Resend the Tor Onion Service private key and contact data from Source to Networked Computer. This command is to be used in situations where the Networked Computer or Relay Program running on it had to be restarted.


### /exit
Exit TFC on all three computers.


### /export (n)
Export (n most recent) messages for active contact/group from the encrypted database on Source/Destination Computer. As this will write the specified logs in plaintext, the action must be confirmed by answering `y` or `yes` to the confirmation prompt and entering the master password to authenticate the action.


### /file
Send file to the active contact or group.


### /fw
View active file transmissions from contacts. (Only shows files sent by contacts that use traffic masking.)


### /help
Display list of TFC commands and their descriptions.


### /history (n)
Display log of (n most recent) messages of active contact or group on Receiver Program. This command will also show (n most recent) sent messages for active contact or group on Transmitter Program. Displaying output messages allows users to cross-compare logs and verify e.g. advanced malware has not changed the content of messages after they were decrypted. Viewing the log file requires entering the master password.


### /localkey
Reinitialize the local key setup.


### /logging
`/logging on` enables logging for the active contact/group.

`/logging off` disables logging for the active contact/group.

`/logging on all` enables logging for all contacts and groups.

`/logging off all` disables logging for all contacts and groups.


### /msg
`/msg Alice` selects contact with nick `Alice`.

`/msg <account>` selects contact with TFC-account `<account>`.

`/msg myGroup` selects group `myGroup`.


### /names
Displays list of contacts and settings related to them

* nickname
* truncated TFC account of contact
* whether messages sent by contact to their window are logged
* whether files sent by contact are accepted
* whether notifications about new messages from contact are displayed when another window is active
* key exchange type and verification status

The command also shows information about groups

* Name of group
* Whether messages sent to the group are logged
* Whether notifications about new messages to the group are displayed when another window is active
* List of group members' nicknames


### /nick
`/nick Alice` changes the nick of active contact to `Alice`.

`/nick myGroup` changes the nick of active group to `myGroup`.


### /notify
`/notify on` enables new message notification privacy for active contact/group.

`/notify off` disables new message notification privacy for active contact/group.

`/notify on all` enables new message notification privacy for all contacts and groups.

`/notify off all` disables new message notification privacy for all contacts and groups.

When the window notification is enabled, and a message is received to another window, it will be displayed for a brief moment in the active window.


### /passwd
`/passwd tx` changes the Transmitter Program's master password.

`/passwd rx` changes the Receiver Program's master password.


### /psk
Send command to Receiver Program that opens a file selection prompt that allows importing the PSK of contact for Receiver Program.


### /reset
Resets the screens of all three computers and erases the ephemeral message log for the active contact/group. This command does not remove logged messages.


### /rm
`/rm Alice` removes the contact with nick `Alice`.


### /rmlogs
`/rmlogs Alice` removes all logs associated with the contact currently associated with nick Alice.

`/rmlogs <account>` removes all logs with the account, even if it is no longer a contact in TFC.

`/rmlogs myGroup` removes all logs associated with the group.


### /store
`/store on` enables file reception for active contact, or members of the active group.

`/store off` disables file reception for active contact, or members of the active group.

`/store on all` enables file reception for all contacts.

`/store off all` disables file reception for all contacts.


### /unread, ' '
Displays list of windows for contacts and groups on Receiver Program that have unread messages.


### /verify
Displays the public key fingerprints of user and contact on Transmitter Program and asks the user to verify them.


### /whisper
Send an "off-the-record*" message to the contact. The message will not be logged unless the recipient has modified their Receiver Program: It does not protect the user from the recipient, only from third parties in cases where the recipient can be trusted.

*Nothing to do with the OTR-protocol.


### /whois
`/whois Alice` displays the TFC account of Alice, e.g. `u5oeq6iizrunvze266ygugokvj36pelrdv22quzon4j4ppff4fpuojyd`

`/whois u5oeq6iizrunvze266ygugokvj36pelrdv22quzon4j4ppff4fpuojyd` displays the nick of the account, e.g., `Alice`.

The latter command is useful when the user wants to verify whose account is in question when the Relay Program (that does not know the nicks of contacts) displays a truncated TFC account.

Both nicks and accounts support tab-complete.


### /wipe
Overwrite all TFC user data from all three computers and power systems off.


## 12. Group management commands

### /group create
`/group create myGroup` creates empty group `myGroup`.

`/group create myGroup Alice Charlie` creates group `myGroup` with members listed in creation.

When a new group is created, Transmitter program will send each member an invitation that contains a list of all members user added to the group, as well as the ID (e.g. `2de6sbn1tCH4R`) of the group.


### /group join

When the user receives a group invitation to their Relay Program, they can join the group with 

`/group join 2de6sbn1tCH4R myGroup Bob Charlie`

All contacts that wish to join must manually create a group that uses the same group ID. The name of the group can be chosen by each joining member. In the unlikely event that group ID already exists, one of the groups needs to be re-created.

Hint: Relay Program knows which of the accounts in group invitations are on user's contact list. The user does not need to do `/whois` on every account in the group to get nicks. They can just tab-complete the accounts displayed by Relay Program and Receiver Program will display nicks of added members in Transmitter/Receiver Program group creation notification. Adding contacts to group this way is safe as it's not possible to add unknown accounts to the group, and the software allows the user to remove any unwanted nicks before sending messages to the group. Transmitter Program will not tab-complete or accept unknown members.

#### WARNING! The user should never join groups the group ID of which was sent to them in a message Receiver Program displays: These group IDs could be used to steal sensitive key data. Always use the default way of manually copying the group ID from group invitation message, displayed by the Relay Program on Networked Computer.


### /group add
`/group add myGroup David` adds the contact with nick `David` to the group.

When a new member is added to an existing group, Transmitter program will ask if a group management message will be sent to new and existing members so that they can synchronize their groups. As a new member, `David` will receive an invitation as if a new group was created.


### /group rm
`/group rm myGroup David` removes the contact with nick `David` from the group.

When one or more existing members are removed from the group, Transmitter Program will ask if the user wants to send a list of removed members to the remaining members. Removed members never receive notification about them being removed. What happens during removal is, the Transmitter Program of the user stops sending group messages to that contact, and the Receiver Program of the user stops displaying messages that the removed contact redirects to the group window. Removing a contact from a group does not prevent them from sending private messages to the user (this can be blocked by removing the contact from TFC), nor does it prevent any other group members from continuing conversation with the removed contact in the group.

`/group rm myGroup` removes group `myGroup`.

When a group is removed, Transmitter Program of user asks if it should send a notification to existing group members about leaving the group. If a contact sends the user a message about leaving the group, they must themselves remove the contact from the group to prevent the contact from being able to secretly read messages the user sends to the group. Such "eavesdropping" cannot be prevented as the encryption key is the same as the one used to encrypt private messages to the contact who left group.


## 13. Settings
Setting names, current and default values, and descriptions can be viewed with command

    /settings

Settings can be changed with

    /set <setting name> <setting value>

Note that settings that affect serial interface require all TFC programs to be restarted. Make sure each program displays a notification that settings will take effect on restart. In the case serial settings are out of sync, the user should either edit each `$HOME/tfc/user_data/*_serial_settings.json` file with text editor, or delete the settings file on all computers to reset the settings. 

## 14. Traffic masking

Traffic masking is a special mode of operation for Transmitter Program that protects metadata about the type, quantity and schedule of communication at the inconvenience of having to lock a contact or group as recipient.

Traffic masking is enabled with the command `/set traffic_masking True`. This deselects the active window and requires the user to choose a contact for the duration of traffic masking. Traffic masking can be deleted with the command `/set traffic_masking False` that again deselects the contact.

During traffic masking Transmitter Program will output a constant stream of noise data, and inject file/message packets when due. This prevents even an attacker who remotely compromises the Networked Computer from determining if and when, and how much communication takes place, as well as the type of communicated data.
