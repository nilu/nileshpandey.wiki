[Model Diagram (current)](https://github.com/Evichat/Evichat/raw/model-diagram/erd.pdf)

### Organizations
* Represent a customer (ie. Law Firm, Corporation)
* Has many Users (should only be lawyers and admins)
* Has many CaseFiles (corresponds to cases)

### Users
* Represents an user on our platform
* Has login credentials
* Has additional metadata and user_type

### CaseFiles
* Represents a court case (could be something else if not used in litigation setting)
* Entity that contains all the collected evidence
* Has many UserContacts and SocialIntegrations (which has all the relevant ContactMessages)

### CaseUsers
* Represents User Access to specific CaseFiless
* Supports the many-to-many relationship between CaseFiles and Users

### UserContacts
* Represents a Contact of the client (for which evidence exists)
* Also represent the sender of a ContactMessage
* Contains contact name as well as phone number or email
* Has many ContactMessages
* Belongs to many SocialIntegrations

### SocialIntegrations
* Represents a Conversation thread (direct messages and group conversations)
* Has many UserContacts and ContactMessages
* Contains platform type through Platforms table (ie. facebook, imessage, gmail, whatsapp)

### UserContactSocialIntegrationMapping
* Supports the many-to-many relationship between UserContacts and SocialIntegrations

### ContactMessages
* Represents a single message in a SocialIntegration
* Could have an Attachment (for messages containing more than just text)

### Attachment
* Belongs to a ContactMessage
* Stores s3 path and url for the uploaded file