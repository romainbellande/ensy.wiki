Database

```mermaid
classDiagram
User "0" --> "*" Referendum
User "0" --> "*" ReferendumVote
Referendum "0" --> "*" ReferendumVote
User "0" --> "*" Proposal

class User {
	string name
  string email
	string externalId
}

class Referendum {
	string name
	string slug
	string? description
	string question
	string[] answers
	ReferendumAnswerKind answerKind
	string[] participantsRoles
	Date? startDate
	Date endDate
	ReferendumVote[] votes

	ReferendumStatus status()
	string? finalVote()
}

class ReferendumVote {
	string? answer
	agree? boolean
}

class ReferendumAnswerKind {
	<<enumeration>>
	YesNo
	Multiple
}

class ReferendumParticipantsKind {
	<<enumeration>>
	All
	ByEmail
	ByRole
}

class ReferendumStatus {
	<<enumeration>>
	NotStarter
	InProgress
	Closed
}
```
