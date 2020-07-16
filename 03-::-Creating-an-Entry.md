# Creating an Entry

## Initial creation
The first step of entry creation is to declare the initial entry struct within `entry.go`

```go
package helloworld

import (
	"github.com/gdbu/dbl"
)

// Entry represents a stored entry within the Controller
type Entry struct {
	// Include dbl.Entry to auto-populate fields/methods needed to match the
	dbl.Entry
}
```

## Adding relationship
Relationships are extremely useful and powerful tools which aid in ensuring quick look-ups. Start by adding the reference field for our entry:

```go
// Entry represents a stored entry within the Controller
type Entry struct {
	// Include dbl.Entry to auto-populate fields/methods needed to match the
	dbl.Entry

	// UserID which Entry is related to, used a relational referenced
	UserID string `json:"userID"`
}
```

Now that our field is added, we need to implement the `GetRelationshipIDs` method:
```go
// GetRelationshipIDs will return the relationship IDs associated with the Entry
func (e *Entry) GetRelationshipIDs() (ids []string) {
	// UserID is our only relationship at the moment. Any number of relationships can
	// be set for entries. Just know that each added relationship is an extra reference
	// to be managed by DBL and stored by the underlying back-end.
	ids = append(ids, e.UserID)
	return
}
```

## Clean-up
Now that we're utilizing `gdbu/dbl` within our `entry.go` file, we can clean-up the `indirect` warning in our `go.mod`:

```bash
go mod tidy
```