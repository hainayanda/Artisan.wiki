# Artisan Bonding
Artisan Bonding is UI data binding mechanism that Artisan have. It could be just for the sake of Observing changes in Value too.

This page divided by 3 section:

* **[Observable State](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#observable-state)**
* **[View State](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#view-state)**
* **[Bonding When Planing](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#bonding-when-planning)**

***

## Observable State
Any variable that marked using `@ObservableState` attributes could be observed. There are 4 types of event which can be observed:
* `willSet` which will be triggered when state will be set
* `didSet` which will be triggered after state is set
* `willGet` which will be triggered when state will be accessed
* `didGet` which will be triggered after state is accessed

To observe those event, you just need to class `observe`:
```swift
class MyClass {
    @ObservableState var some: String

    func observeSome() {
        $some.observe(observer: self)
            .willSet(then: { observer, changes in
                // do something with changes
            })
            .didSet(then: { observer, changes in
                // do something with changes
            })
            .willGet(then: { observer, value in
                // do something with value
            })
            .didGet(then: { observer, value in
                // do something with value
            })
    }
}
```

The `didSet` and `willSet` will emit `Changes<TypeOfObservable>` which is struct that declare like this:

```swift
public struct Changes<Change> {
    public var new: Change
    public var old: Change
    public var trigger: Trigger
}
```

the Trigger enumeration are contains:
* **view(UIView)** if the trigger is coming from `UIView`
* **state** if the trigger is coming from the state
* **bond** if the trigger is coming when bonding
* **invoked** if the trigger is coming from manual invoke
***

The `didGet` and `willGet` will emit the value of the state. Otherwise the observer is referenced weakly and will be unboxed before call the closure. If the observer is already cleaned by `ARC`, then it will not run.

If you prefer to use method of observer instead of closure, you could just do something like this:
```swift
class MyClass {
    @ObservableState var some: String

    func observeSome() {
        $some.observe(observer: self)
            .willSet(thenCall: MyClass.someWillSet)
            .didSet(thenCall: MyClass.someDidSet)
            .willGet(thenCall: MyClass.someWillGet)
            .didGet(thenCall: MyClass.someDidGet)
    }
    
    func someWillSet(_ changes: Changes<String>) {
        // do something with changes
    }
    
    func someDidSet(_ changes: Changes<String>) {
        // do something with changes
    }
    
    func someWillGet(_ accessed: String) {
        // do something with value
    }
    
    func someDidGet(_ accessed: String) {
        // do something with value
    }
}
```

## View State

***

## Bonding When Planing
Bonding can be occurs when planing. To read more about Artisan Plan read [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Plan)