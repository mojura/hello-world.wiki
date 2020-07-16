# Expanding Entry
Now that we've established our initial controller foundation, we can start to expand our `Entry` so that we can do something useful!

## Adding fields to `Entry` ([502afb6](https://github.com/gdbu/hello-world/commit/502afb64c08fa2bc2bbae8378eb37e80ada7bb56))
Adding fields to the `Entry` will allow us to store additional information within the `Entry`

```go
// Entry represents a stored entry within the Controller
type Entry struct {
	// Include dbl.Entry to auto-populate fields/methods needed to match the
	dbl.Entry

	// UserID which Entry is related to, used a relational referenced
	UserID string `json:"userID"`

	// Greeting represents the favorite greeting of the related user
	Greeting string `json:"greeting"`
	// FavoriteTimeOfDay represents the favorite time of day of the related user
	FavoriteTimeOfDay string `json:"favoriteTimeOfDay"`
}
```

## Validating new `Entry` fields ([eb4bace](https://github.com/gdbu/hello-world/commit/eb4bacebb329e376dd50d12a42e3119fa0bc5a97))
Our additional fields have been added. Next, we must create our additional validation errors:

```go
const (
	// ErrEmptyUserID is returned when the User ID for an Entry is empty
	ErrEmptyUserID = errors.Error("invalid user ID, cannot be empty")
	// ErrFavoriteGreeting is returned when the Greeting for an Entry is empty
	ErrFavoriteGreeting = errors.Error("invalid greeting, cannot be empty")
	// ErrEmptyFavoriteTimeOfDay is returned when the Favorite time of day for an Entry is empty
	ErrEmptyFavoriteTimeOfDay = errors.Error("invalid favorite time of day, cannot be empty")
)
```

Finally, we need to update our `Validate` method to include our new required fields:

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

	if len(e.Greeting) == 0 {
		// Greeting is empty, append ErrEmptyGreeting
		errs.Push(ErrEmptyGreeting)
	}

	if len(e.FavoriteTimeOfDay) == 0 {
		// Favorite time of day is empty, append ErrEmptyFavoriteTimeOfDay
		errs.Push(ErrEmptyFavoriteTimeOfDay)
	}

	// Note: If error list is empty, a nil value is returned
	return errs.Err()
}
```