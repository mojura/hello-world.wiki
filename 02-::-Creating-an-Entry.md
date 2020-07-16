# Creating an Entry

## Initial creation ([f858322](https://github.com/gdbu/hello-world/commit/f858322429fba933d078f8cb068f3de40c8fc194))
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

## Adding relationship ([564ffea](https://github.com/gdbu/hello-world/commit/564ffeaee2b8c03cf003a54abd367ffcecba3762))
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

## Clean-up ([1bb8676](https://github.com/gdbu/hello-world/commit/1bb8676a47dd5ad3b53fcb77d794396e44e496ac))
Now that we're utilizing `gdbu/dbl` within our `entry.go` file, we can clean-up the `indirect` warning in our `go.mod`:

```bash
go mod tidy
```

## Adding `Validate` method ([94fa1e8](https://github.com/gdbu/hello-world/commit/94fa1e809aa5ef91d8a38d96f61f68004795991b))
Having a `Validate` method as a single source of truth for the validity of an `Entry` is a recommended pattern. It provides a universal location to check and ensure an `Entry` has all the required fields. To start - let's add `Hatch1fy/errors` library to our `go mod`, this will make our validation process easier.

```bash
% go get github.com/Hatch1fy/errors
# Output:
% go mod tidy
# Output:
```

Now that we have included `Hatch1fy/errors` we can utilize it to create our first validation error. Let's declare our errors const block directly above our `Entry` struct declaration:

```go
const (
	// ErrEmptyUserID is returned when the User ID for an Entry is empty
	ErrEmptyUserID = errors.Error("invalid user ID, cannot be empty")
)
```

All the ancillary steps have been complete, now we can implement our `Validate` method:

```go
// Validate will ensure an Entry is valid
func (e *Entry) Validate() (err error) {
	// An error list allows us to collect all the errors and return them as a group
	var errs errors.ErrorList
	// Check to see if User ID is set
	if len(e.UserID) == 0 {
		// User ID is empty, append ErrEmptyUserID
		errs.Push(ErrEmptyUserID)
	}

	// Note: If error list is empty, a nil value is returned
	return errs.Err()
}
```