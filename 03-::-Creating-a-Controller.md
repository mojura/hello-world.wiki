# Creating a Controller

## Initial creation ([252fbb1](https://github.com/gdbu/hello-world/commit/252fbb158dea4cd3242e6534890818c0e36a7c31))
The first step of `Controller` creation is to declare the initial `Controller` struct within `controller.go`.

```go
package helloworld

import "github.com/gdbu/dbl"

// Controller represents a management layer to facilitate the retrieval and modification of Entries
type Controller struct {
	// Core will manage the data layer and will utilize the underlying back-end
	c *dbl.Core
}
```

## Adding `New` func ([efc95a6](https://github.com/gdbu/hello-world/commit/efc95a65da458d040be7f6203d169d4ac0d7aac7))
Implementing a `New` func will allow for services using your control to properly initialize the `Controller`.

*Note: It is preferred that this is placed immediately above the `Controller` struct declaration*

```go
// New will return a new instance of the Controller
func New(dir string) (cc *Controller, err error) {
	var c Controller
	// Initialize a new instance of dbl.Core, we pass it the following values:
	//	- Name of the controller (Must be unique, used to create the database files)
	//	- Directory location to persist data
	//	- Example Entry value (Used to populate reflected values)
	if c.c, err = dbl.New("helloWorld", dir, &Entry{}); err != nil {
		return
	}

	// Assign pointer reference to our controller
	cc = &c
	return
}
```

## Add `New` method ([9b2890e](https://github.com/gdbu/hello-world/commit/9b2890eeaf20bf222f7ce1bfaa35e66c7f0d0340))
Implementing a `New` method allows for a service to insert new `Entries` into a controller.

*Note: This method should be the first exported method of the `Controller`*

```go
// New will insert a new Entry to the back-end
// Note: ID, CreatedAt, UpdatedAt will all be auto-set by dbl.Core
func (c *Controller) New(e Entry) (createdID string, err error) {
	// Attempt to validate Entry
	if err = e.Validate(); err != nil {
		// Entry is not valid, return validation error
		return
	}

	// Entry is valid!

	// Insert Entry into dbl.Core and return the results
	return c.c.New(&e)
}
```

## Adding `Get` method ([200b795](https://github.com/gdbu/hello-world/commit/200b795dc6d2fac0f3c4d868f522a150bfbb6447))
Implementing a `Get` method will allow services utilizing your library to get an `Entry` by `ID`.

```go
// Get will retrieve an Entry which has the same ID as the provided entryID
func (c *Controller) Get(entryID string) (entry *Entry, err error) {
	var e Entry
	// Attempt to get Entry with the provided ID, pass reference to entry for which values to be applied
	if err = c.c.Get(entryID, &e); err != nil {
		// No entry with the provided ID was found, return error
		return
	}

	// Assign reference to retrieved Entry
	entry = &e
	return
}
```

## Adding `GetByUser` method ([fd87936](https://github.com/gdbu/hello-world/commit/fd87936fb44f203a6054fdeb1ff22c4310f508dc))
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

We must now update our initialization of `dbl.Core` to include the relationships:

```go
// New will return a new instance of the Controller
func New(dir string) (cc *Controller, err error) {
	var c Controller
	// Initialize a new instance of dbl.Core, we pass it the following values:
	//	- Name of the controller (Must be unique, used to create the database files)
	//	- Directory location to persist data
	//	- Example Entry value (Used to populate reflected values)
	//	- Appended list of relationship keys
	if c.c, err = dbl.New("helloWorld", dir, &Entry{}, relationships...); err != nil {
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
	// Attempt to get the Entries related to the userID, passing the:
	//	- Relationship type (Users)
	//	- Relationship ID (userID)
	//	- Entries slice to be appended to
	if err = c.c.GetByRelationship(relationshipUsers, userID, &entries); err != nil {
		// No entry with the provided ID was found, return error
		// Note: Utilizing this err/return pattern will yield in less mistakes if/when logic is expanded below
		return
	}

	return
}
```

## Adding `ForEach` method ([3779d68](https://github.com/gdbu/hello-world/commit/3779d687740ba12ad4a74145cd4b53a424b3e579),[454900b](https://github.com/gdbu/hello-world/commit/454900b3574802eb03bdcf758ce8f981d8d5ec9e))
Implementing a `ForEach` method will allow a service to iterate through all `Entries` within `dbl.Core`

```go
// ForEach will iterate through all Entries
// Note: The error constant dbl.Break can returned by the iterating func to end the iteration early
func (c *Controller) ForEach(fn func(*Entry) error) (err error) {
	// Iterate through all entries
	err = c.c.ForEach(func(key string, val dbl.Value) (err error) {
		// Attempt to assert the value as an *Entry
		e, ok := val.(*Entry)
		// Ensure assertion was successful
		if !ok {
			// Invalid type provided, return error
			err = fmt.Errorf("invalid entry type, expected %T and received %T", e, val)
			return
		}

		// Pass iterating Entry to iterating function
		return fn(e)
	})

	return
}
```

## Adding `ForEachByUser` method ([cd07276](https://github.com/gdbu/hello-world/commit/cd07276abc2154f4bf7a9aa2f34db00df9ab4601),[e5035c5](https://github.com/gdbu/hello-world/commit/e5035c5083e545876e7d15b7ac55bf1bd4ce87b5))
Implementing a `ForEachByUser` method will allow a service to iterate through all `Entries` related to a given `User` within `dbl.Core`

```go
// ForEachByUser will iterate through all Entries for a provided userID
// Note: The error constant dbl.Break can returned by the iterating func to end the iteration early
func (c *Controller) ForEachByUser(userID string, fn func(*Entry) error) (err error) {
	// Iterate through all entries
	err = c.c.ForEachRelationship(relationshipUsers, userID, func(key string, val dbl.Value) (err error) {
		// Attempt to assert the value as an *Entry
		e, ok := val.(*Entry)
		// Ensure assertion was successful
		if !ok {
			// Invalid type provided, return error
			err = fmt.Errorf("invalid entry type, expected %T and received %T", e, val)
			return
		}

		// Pass iterating Entry to iterating function
		return fn(e)
	})

	return
}
```

## Adding `Update` method ([4af30b2](https://github.com/gdbu/hello-world/commit/4af30b2766612515ce152fa80ff2ad52069f1f4b))
Implementing an `Update` method will allow a service to update `Entries` within `dbl.Core`

```go
// Update will update the Entry for a given entryID
func (c *Controller) Update(entryID string, e Entry) (err error) {
	// Attempt to validate Entry
	if err = e.Validate(); err != nil {
		// Entry is not valid, return validation error
		return
	}

	// Entry is valid!

	// Insert Entry into dbl.Core and return the results
	return c.c.Edit(entryID, &e)
}
```

## Adding `Delete` method ([3779d68](https://github.com/gdbu/hello-world/commit/3779d687740ba12ad4a74145cd4b53a424b3e579#diff-e30be89bfd41a0c219178028b9971a32R125))
Implementing a `Delete` method will allow for a service to delete an `Entry` from `dbl.Core`

```go
// Delete will remove an Entry for a given entryID
func (c *Controller) Delete(entryID string) (err error) {
	// Remove Entry from dbl.Core
	return c.c.Remove(entryID)
}
```

## Adding `Close` method ([9ed8e2c](https://github.com/gdbu/hello-world/commit/9ed8e2c455c8bf50d40f457c7123c6c9603b0e42))
Implementing a `Close` func will allow for the `Controller` to be properly closed when a service is shutting down.

*Note: It is preferred that this is the last exported method for the `Controller`

```go
// Close will close the controller and it's underlying dependencies
func (c *Controller) Close() (err error) {
	// Since we only have one dependency, we can just call this func directly
	return c.c.Close()
}
```
