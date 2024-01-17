# Creating a Controller

## Initial creation
The first step of `Controller` creation is to declare the initial `Controller` struct within `controller.go`.

```go
package helloworld

import "github.com/mojura/mojura"

// Controller represents a management layer to facilitate the retrieval and modification of Entries
type Controller struct {
	// Mojura will manage the data layer and will utilize the underlying back-end
	c *mojura.Mojura[*Entry]
}
```

## Adding `New` func
Implementing a `New` func will allow for services using your control to properly initialize the `Controller`.

*Note: It is preferred that this is placed immediately above the `Controller` struct declaration*

```go
// New will return a new instance of the Controller
func New(dir string) (cc *Controller, err error) {
	var c Controller
	// Make options with:
	//	- Database name
	//	- Data directory
	opts := mojura.MakeOpts("helloWorld", dir)

	// Initialize a new instance of mojura.Mojura, we pass it the following values:
	//	- Options
	//	- Appended list of relationship keys
	if c.c, err = mojura.New[*Entry](opts); err != nil {
		return
	}

	// Assign pointer reference to our controller
	cc = &c
	return
}
```

## Add `New` method
Implementing a `New` method allows for a service to insert new `Entries` into a controller.

*Note: This method should be the first exported method of the `Controller`*

```go
// New will insert a new Entry to the back-end
// Note: ID, CreatedAt, UpdatedAt will all be auto-set by mojura.Mojura
func (c *Controller) New(e Entry) (created *Entry, err error) {
	// Attempt to validate Entry
	if err = e.Validate(); err != nil {
		// Entry is not valid, return validation error
		return
	}

	// Entry is valid!

	// Insert Entry into mojura.Mojura and return the results
	return c.c.New(&e)
}
```

## Adding `Get` method
Implementing a `Get` method will allow services utilizing your library to get an `Entry` by `ID`.

```go
// Get will retrieve an Entry which has the same ID as the provided entryID
func (c *Controller) Get(entryID string) (entry *Entry, err error) {
	// Attempt to get Entry with the provided ID, if no entry exists mojura.ErrEntryNotFound will be returned
	return c.c.Get(entryID)
}
```

## Adding `GetByUser` method
Implementing a `GetByUser` method will allow services utilizing your library to get all `Entries` related to a `User ID`. First, a relationship key must be declared:

```go
// Relationship key const block
const (
	// relationshipUsers represents the key for the UserID relationship
	relationshipUsers = "users"
)

// relationships is a collection of all the supported relationship keys
// Note: Utilizing this pattern makes it easier to expand the relationship list in the future
var relationships = []string{
	relationshipUsers,
}
```

We must now update our initialization of `mojura.Mojura` to include the relationships:

```go
// New will return a new instance of the Controller
func New(dir string) (cc *Controller, err error) {
	var c Controller
	// Make options with:
	//	- Database name
	//	- Data directory
	opts := mojura.MakeOpts("helloWorld", dir)

	// Initialize a new instance of mojura.Mojura, we pass it the following values:
	//	- Options
	//	- Appended list of relationship keys
	if c.c, err = mojura.New[*Entry](opts, relationships...); err != nil {
		return
	}

	// Assign pointer reference to our controller
	cc = &c
	return
}
```

Now that our relationships have been declared and applied, we can write our `GetByUser` method!

```go
// GetByUser will retrieve all Entries related to the provided userID by way of the Users relationship
func (c *Controller) GetByUser(userID string) (entries []*Entry, err error) {
	// Create user relationship match filter for provided user ID
	ownedByUser := filters.Match(relationshipUsers, userID)
	// Initialize opts with the user filter
	opts := mojura.NewFilteringOpts(ownedByUser)

	// Get all matching entries
	if entries, _, err = c.c.GetFiltered(opts); err != nil {
		// No entry with the provided ID was found, return error
		// Note: Utilizing this err/return pattern will yield in less mistakes if/when logic is expanded below
		return
	}

	return
}
```

## Adding `ForEach` method
Implementing a `ForEach` method will allow a service to iterate through all `Entries` within `mojura.Mojura`

```go
// ForEach without any filters will iterate through all Entries
// Note: The error constant mojura.Break can returned by the iterating func to end the iteration early
func (c *Controller) ForEach(fn func(*Entry) error, filters ...mojura.Filter) (err error) {
	// Initialize opts with the provided filters
	opts := mojura.NewFilteringOpts(filters...)
	// Iterate through all entries
	err = c.c.ForEach(func(key string, e *Entry) (err error) {
		// Pass iterating Entry to iterating function
		return fn(e)
	}, opts)
	return
}
```

## Adding `ForEachByUser` method
Implementing a `ForEachByUser` method will allow a service to iterate through all `Entries` related to a given `User` within `mojura.Mojura`

```go
// ForEachByUser will iterate through all Entries for a provided userID
// Note: The error constant mojura.Break can returned by the iterating func to end the iteration early
func (c *Controller) ForEachByUser(userID string, fn func(*Entry) error) (err error) {
	// Create user relationship match filter for provided user ID
	ownedByUser := filters.Match(relationshipUsers, userID)
	// Call ForEach with the ownedByUser filter
	return c.ForEach(fn, ownedByUser)
}
```

## Adding `Update` method
Implementing an `Update` method will allow a service to update `Entries` within `mojura.Mojura`

```go
// Update will update the Entry for a given entryID
func (c *Controller) Update(entryID string, e Entry) (updated *Entry, err error) {
	// Attempt to validate Entry
	if err = e.Validate(); err != nil {
		// Entry is not valid, return validation error
		return
	}

	// Insert Entry into mojura.Mojura and return the results
	return c.c.Update(entryID, func(orig *Entry) (err error) {
		orig.FavoriteTimeOfDay = e.FavoriteTimeOfDay
		orig.Greeting = e.Greeting
		return
	})
}
```

## Adding `Delete` method
Implementing a `Delete` method will allow for a service to delete an `Entry` from `mojura.Mojura`

```go
// Delete will remove an Entry for a given entryID
func (c *Controller) Delete(entryID string) (deleted *Entry, err error) {
	// Remove Entry from mojura.Mojura
	return c.c.Delete(entryID)
}
```

## Adding `Close` method
Implementing a `Close` func will allow for the `Controller` to be properly closed when a service is shutting down.

*Note: It is preferred that this is the last exported method for the `Controller`

```go
// Close will close the controller and it's underlying dependencies
func (c *Controller) Close() (err error) {
	// Close database
	return c.c.Close()
}
```
