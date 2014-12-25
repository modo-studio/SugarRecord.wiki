## Integrate in your project
Cocoapods doesn't support support Swift libraries yet so the instalation process has to be manual. To import SugarRecord into your project:

1. Get the project integrating it using **git submodules** `git submodule add https://github.com/sugarrecord/sugarrecord myproject/libraries` or just downloading and copying.
2. Depending on your requirements you have to:

| **Configuration**  | **Files to drag into your project structure**               | **Setup required in your project**                                                                                                             |
|--------------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| CoreData           | library/Core library/CoreData/Base                          | Add the CoreData framework                                                                                                                     |
| CoreData + RestKit | library/Core library/CoreData/Base library/CoreData/RestKit | Add the CoreData framework<br> Install RestKit using CocoaPods<br> Import RestKit in your project header file. Otherwise Swift won't recognize RestKit |
| Realm              | library/Core library/Realm                                  | Add Realm following the [steps](http://realm.io/docs/cocoa/0.88.0/)                                                                            |

### The Cocoapods way
CocoaPods for Swift is still *experimental*. Try it but it might not work properly:

1. Copy the `Gemfile` file of this repo into your project's folder
2. Execute `bundle install`
3. Setup your `Podfile` depending on the technology stack you are looking for your project

```ruby
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'
pod 'SugarRecord/CoreData', :git => 'https://github.com/SugarRecord/SugarRecord.git', :tag => '1.0.4'
pod 'SugarRecord/CoreData+RestKit', :git => 'https://github.com/SugarRecord/SugarRecord.git', :tag => '1.0.4'
pod 'SugarRecord/Realm', :git => 'https://github.com/SugarRecord/SugarRecord.git', :tag => '1.0.4'
```

4. Install **using** `bundle exec pod install`
5. The library should be integrated with your project. Open it from the `.xcworkspace` file.


## Initialize SugarRecord with a stack

SugarRecord needs you to pass the stack you are going to work with *(you can learn more about stacks [here](TODO))*. There are some stacks availables to use directly but you can implement your own regarding your needs. Keep in mind that it's important to set it because otherwise SugarRecord won't have a way communicate your models with the database. Take a look how it would be using the default stack of Realm and CoreData:

```swift
// Example initializing SugarRecord with the default Realm
SugarRecord.addStack(DefaultREALMStack(stackName: "MyDatabase", stackDescription: "My database using the lovely library SugarRecord"))

// Example initializing SugarRecord with the default CoreData stack
let stack: DefaultCDStack = DefaultCDStack(databaseName: "Database.sqlite", automigrating: true)
SugarRecord.addStack(stack)
```

## App's lifecycle notifications

Once you have the stack set, a connection between SugarRecord and your app's lifecycle is **REQUIRED** in order to execute cleaning and saving internal tasks. **Ensure** you have the following calls in your app delegate:

```swift
func applicationWillResignActive(application: UIApplication!) {
  SugarRecord.applicationWillResignActive()
}

func applicationWillEnterForeground(application: UIApplication!) {
  SugarRecord.applicationWillEnterForeground()
}

func applicationWillTerminate(application: UIApplication!) {
  SugarRecord.applicationWillTerminate()
}
```

## Setup the log level

By default the log level of the library is `Info`. If you want to change it you can do it with:

```swift
SugarRecordLogger.currentLevel = SugarRecordLogger.logLevelVerbose
```