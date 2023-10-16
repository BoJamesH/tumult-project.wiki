## User Stories

### User Registration and Authentication:
- **As a new user**, I need to **register for an account** by providing a **unique username and email**.
- **As a registered user**, I should be able to **log in** using my **username and password**.
- **As a logged-in user**, I expect my password to be **securely hashed and securely stored**.
- **As a registered user**, it is essential that the system **verifies my credentials** during the login process.

### Server Management:
- **As a user**, I want to **browse a list of publicly available servers** upon visiting the application.
- **As a user**, I need the capability to **create a new server** with a **unique name**.
- **As a server owner**, I should be able to **modify server details**, including its **name**.
- **As a server owner**, I should have the ability to **delete servers I own**, which includes the removal of associated **channels** and **messages**.

### Channel Management:
- **As a user**, I want to **access a list of all public channels** within a server.
- **As a server owner**, I need to be able to **create new channels** within my server.
- **As a channel owner**, I should be able to **update channel details**, such as its **name**.
- **As a channel owner**, I should have the ability to **delete channels I own**, which also involves removing associated **messages**.

### Message Handling:
- **As a user**, I want to **view all messages within a channel**.
- **As a user**, I need to be able to **compose new messages within a channel**.
- **As a message sender**, I expect the capability to **edit messages I've sent within a channel**.
- **As a message sender**, I should be able to **delete messages I've sent within a channel**.

### Reactions:
- **As a user**, I want to **see all reactions on a message**.
- **As a user**, I need to be able to **add my reactions to a message**.
- **As a user**, I should have the option to **remove my reaction(s) from a message**.

### Bonus Features, ComingSoonTm:
- **As a user**, I want to **access all direct messages between me and another user** (if the direct messages feature is enabled).
- **As a user**, I should be able to **initiate new direct messages** (if the direct messages feature is enabled).
- **As a direct message sender**, I need to be able to **edit messages I've sent** (if the direct messages feature is enabled).
- **As a direct message sender**, I should be able to **delete messages I've sent** (if the direct messages feature is enabled).

### Real-Time Communication:
- **As a user**, I expect to **receive real-time updates on new messages and reactions** through WebSockets.
