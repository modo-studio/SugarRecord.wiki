## What is SugarRecord?
SugarRecord is a data management library designed to make working with **CoreData** and **Realm** simpler. Thanks to SugarRecord you’ll be able to use **CoreData/Realm** with just a few lines of code:

1. Choose your preferred stack from the provided stacks (_you can also implement your own!_)
2. Enjoy how easy database operations are with our library

The library is completely written in Swift and is fully tested to ensure the behavior is as expected.

**NOTE: We have a Google Group where you can leave your questions, doubts, suggestions, and other comments [here]. We also have a blog where we’ll post about the library’s development which you can check out [here].**

**The library was started by [@pepibumur](http://www.twitter.com/pepibumur) and is now maintained by [@dchavezlive](https://twitter.come/dchavezlive)**

## Features

- Support for Realm and CoreData using same syntax
- Multiple stacks (for Realm, CoreData, CoreData+iCloud)
- Simple and modern syntax, forget about complicated lines of code to fetch your last 20 users!
- Written 100% in Swift and compatible with Swift projects
- Compatible with OSX and iOS
- Fully documented with a playground tutorial and an updated Wiki page
- Fully tested (all components are tested using XCTest)
- Actively supported, issues covered in less than a week.
- More powerful features to discover!

## Components

![image](https://raw.githubusercontent.com/SugarRecord/SugarRecord/develop/Resources/scheme.png)
The scheme above shows the structure of SugarRecord. It's formed by:
- **Database Models Extensions**: Adds our custom syntax that links these models with SugarRecord and the database.
- **Finder**: SugarRecord custom element to abstract the querying components from the type of storage (Realm or CoreData)
- **Core**: Main component of the library that translates Save/Delete/Find calls into the appropriate internal operations for the stack.
- **SugarRecord contexts**: Although Realm doesn't have contexts as we have in CoreData, we have created abstracted contexts that surround the user operations with models independently of which stack you’re using. Yeah!
- **Stack**: The storage stack is another key piece in SugarRecord because it knows how and when to persist/fetch/delete your objects into the database. You can tell SugarRecord which stack it should use.

## Mailing list

If you want to stay updated we have a mailing list. We'll send emails with new updates, features, important bugs fixed, ...

[![image](https://cdn0.iconfinder.com/data/icons/flat-designed-circle-icon/128/mail.png)](http://eepurl.com/57tqX)

## Versions

### Version 1.0.2 Beta - Features
- Updated the project structure to package the libary in bundles
- Added `cancelWriting()` feature
- Filled the Wiki page of the project
- Added autoSaving property for CoreData stacks

### Version 1.0.1 Beta - Features
- Playground tutorial to learn how to use SugaRecord
- **Migrations** support
- **Count** methods
```swift
CoreDataObject.all().count()
```
- Swift custom **operators**
```swift
var person = context <- Person.self // Object creation in a given context
var person = Person.self++ // Object creation in the default context
Person.self += person // Object saving
Person.self -= person // Object deletion
```
- **FetchedResultsController** support
```swift
CoreDataObject.all().fetchedResultsController("name")
```
- Stack for **iCloud**

### Version 1.0 Beta - Features

- 100% **Unit Test** Coverage
- Complete **Documentation** in CocoaDocs and tutorials made with Playgrounds
- Fully redesigned structure based on stacks 
- **REALM support**
- Fully detailed steps to **integrate all components in your project** (*while waiting the integration of CocoaPods*)

*Note: It's going to suppose a big step to SugarRecord because it's going to make it more flexible for all kind of developers. You can use the current initial version of SugarRecord 0.2 (master branch).*