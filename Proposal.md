## Summary

The Proposal feature goal is to let users to submit proposals where discussions can be made. Users can vote for the proposals they like the most.

## Database

```mermaid
classDiagram
User "0" --> "*" Proposal
Proposal "0" --> "*" ProposalMessage
User "0" --> "*" ProposalMessage

class User {
	string name
  string email
	string externalId
}

class Proposal {
	User author
	string title
	text	 description
	User[] upVotes
	ProposalMessage messages
}

class ProposalMessage {
	User author
	string message
}
```
