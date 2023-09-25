Database Schema:
![image](https://github.com/BoJamesH/tumult-project/assets/128858490/66ffc62a-7b32-4f80-809c-5b4529948490)

Features:
## Servers
- Users should be able to view all publicly created servers. ✅
- Users should be able to create new servers. ✅
- Users should be able to update servers they created. ✅
- Users should be able to delete servers they created. ✅

## Channels
- Users should be able to view all public channels in a server. ✅
- Users should be able to create new channels in a server they own. ✅
- Users should be able to update channels they created. ✅
- Users should be able to delete channels they created. ✅

## Messages
- Users should be able to view all messages in a channel. ✅
- Users should be able to create new messages. ✅
- Users should be able to update messages they sent. ✔
- Users should be able to delete messages they sent. ✔




## Reactions
- Users should be able to view all reactions on a message.  ✅
- Users should be able to add reactions to a message. ✅
- Users should be able to remove their reaction(s) from a message. ✔

## Bonus: Threads
- Users should be able to view all threads within a channel. ❌
- Users should be able to create a thread off of a message. ❌

## Bonus: Direct Messages
- Users should be able to view all direct messages between them and another user. ☑
- Users should be able to create new direct messages. ☑
- Users should be able to update messages they sent. ☑
- Users should be able to delete messages they sent. ☑

## User Story Rough Draft

### User Registration and Authentication:
- As a new user, I want to be able to register for an account with my username and email.
- As a registered user, I want to be able to log in using my username and password.
- As a logged-in user, I want my password to be securely hashed and stored.
- As a registered user, I want the system to verify my credentials during login.

### Server Management:
- As a user, I want to see a list of publicly created servers when I visit the application.
- As a user, I want to create a new server with a unique name.
- As a server owner, I want to update the server details, including its name.
- As a server owner, I want to delete a server I own, which also deletes associated channels and messages.

### Channel Management:
- As a user, I want to view all public channels within a server.
- As a server owner, I want to create a new channel within my server.
- As a channel owner, I want to update the channel details, such as its name.
- As a channel owner, I want to delete a channel I own, which also deletes associated messages.

### Message Handling:
- As a user, I want to view all messages in a channel.
- As a user, I want to create a new message in a channel.
- As a message sender, I want to update messages I sent within a channel.
- As a message sender, I want to delete messages I sent within a channel.

### Reactions:
- As a user, I want to view all reactions on a message.
- As a user, I want to add my reaction to a message.
- As a user, I want to remove my reaction(s) from a message.

### Bonus Features (if applicable):
- As a user, I want to view all threads within a channel (if threads feature is enabled).
- As a user, I want to create a new thread off of a message (if threads feature is enabled).
- As a user, I want to view all direct messages between me and another user (if direct messages feature is enabled).
- As a user, I want to create new direct messages (if direct messages feature is enabled).
- As a direct message sender, I want to update messages I sent (if direct messages feature is enabled).
- As a direct message sender, I want to delete messages I sent (if direct messages feature is enabled).

### Real-Time Communication:
- As a user, I want to see real-time updates on new messages and reactions using WebSockets.

