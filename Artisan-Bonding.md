# Artisan Bonding
Artisan Bonding is UI data binding mechanism that Artisan have. It could be just for the sake of Observing changes in Value too.

This page divided by 2 section which all have subsections:

* **[Observable State](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#observable-state)**
> * **[Basic Observing](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#basic-observing)**
> * **[Delaying Observer Set Call](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#delaying-observer-set-call)**
> * **[Removing Observer](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#removing-observer)**
> * **[Manual Invoke](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#manual-invoke)**
* **[View State](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#view-state)**
> * **[Basic Bonding](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#basic-bonding)**
> * **[Apply and Map](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#apply-and-map)**
> * **[Partial Bonding](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#partial-bonding)**
> * **[Bonding When Planing](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding#bonding-when-planing)**

***

## Observable State

### Basic Observing
Any variable that marked using `@ObservableState` attributes could be observed. There are 4 types of event which can be observed:
* `willSet` which will be triggered when state will be set
* `didSet` which will be triggered after state is set
* `willGet` which will be triggered when state will be accessed
* `didGet` which will be triggered after state is accessed

To observe those event, you just need to call `observe` from `@ObservableState` `projectedValue`:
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

The `didGet` and `willGet` will emit the value of the state. 

The observer is weak referenced and will be unboxed before calling the closure. If the observer is already cleaned by `ARC`, then it will not call any observing closure.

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
`ObservableState` could observed by many observer. It could not create a retain cycle since all the observer are weak referenced.
The observe method actually have 3 parameters which 2 of them are optional:

* `func observe<Observer: AnyObject>(observer: Observer, on dispatcher: DispatchQueue, syncIfPossible: Bool) -> PropertyObservers<Observer, Wrapped>`

`dispatcher` is the `DispatchQueue` where the observing closure will be run, if this is empty, it will use the same `DispatchQueue` when the observer first registered or use main if fail to get the current `DispatchQueue`.
default value of `syncIfPossible` is true. if this is true, then it will check the current `DispatchQueue` when event is triggered and if the current `DispatchQueue` is the same as observing `DispatchQueue`, it will run right away synchronously. If the value is false, it will dispatch the observing closure asynchronously into the observer dispatcher. Example:

```swift
class MyClass {
    @ObservableState var some: String

    func observeSome() {
        $some.observe(observer: self, on: .main, syncIfPossible: false)
            .didSet(then: { observer, changes in
                // do something with changes
            })
    }
}
```
The didSet closure at the example above will always be run at main `DispatchQueue` asynchronously.

The lifecycle of `ObservableState` could be described by diagram below:

![](https://github.com/nayanda1/Artisan/blob/main/ObservableState_lifecycle.png)


### Delaying Observer Set Call

Sometimes you just want to delay some observing because if the value is coming too fast, it could be bottleneck some of your business logic like when you call API or some. You could always delaying multiple didSet by time interval:

```swift
class MyClass {
    @ObservableState var some: String

    func observeSome() {
        $some.observe(observer: self)
            .delayMultipleSetTrigger(by: 1)
            .didSet(then: { observer, changes in
                // do something with changes
            })
    }
}
```

At the example, if there is multiple set occurs under 1 second, it will only call didSet closure twice, at first trigger with first changes and then one second after with latest changes.

The lifecycle of `ObservableState` delayed mechanism could be described by diagram below:

![](https://github.com/nayanda1/Artisan/blob/main/ObservableState_delayed_lifecycle.png)


### Removing Observer

To remove observer, all you need to do is just call one of this method:
* `func remove<Observer>(observer: Observer)` which will remove all closure associated with observer
* `func removeAllObservers()` which will remove all observers

### Manual Invoke

You could invoke didSet manually so it will call all observers closure by call:
* `invokeWithCurrentValue()`

***

## View State

### Basic Bonding

`ViewState` is actually subclass of `ObservableState`, but with UI Data Binding capabilities. To bind any View State with UI Data, all you need to do is call `bonding` method:

```swift
class MyClass {

    var textField: UITextField = .init()

    @ViewState var text: String?

    func observeText() {
        $text.bonding(with: textField, \.text)
    }
}
```

At the above example, the `text` will be bond with `textField.text` which means if `textField.text` is changing, the `text` will be change too. It will apply for `text` too, when the `text` is change, then `textField.text` will be changed too. This called two way binding. `ViewState` can only be bond with one View data

You could also observe any change occurs in the view by using `viewDidSet` method:

```swift
class MyClass {

    var textField: UITextField = .init()

    @ViewState var text: String?

    func observeSome() {
        $text.bonding(with: textField, \.text)
            .viewDidSet(then: { textField, changes in
                // do something with changes
            })
    }
}
```

Which will only be called when there's changes from the view. This closure is different than observer method, it will only be assigned with one closure at a time.
Fortunately since the `ViewState` is subclass of `ObservableState`, you could always use observe method like you could do with `ObservableState`:

```swift
class MyClass {

    var textField: UITextField = .init()

    @ViewState var text: String?

    func observeSome() {
        $text.bonding(with: textField, \.text)
            .observe(observer: self)
            .delayMultipleSetTrigger(by: 1)
            .didSet(then: { observer, changes in
                // do something with changes
            })
    }
}
```

### Apply and Map
There are two other method for two way binding `map(from:_:)` and `apply(into:_:)`:
* `map(from:_:)` same like basic bonding, but will assign the current value from UI Data to ViewState during bonding
* `apply(into:_:)` same like basic bonding, but will assign the current value from ViewState to UI Data during bonding

Example:
```swift
class MyClass {

    var textField: UITextField = .init()
    var imageView: UIImageView = .init()

    @ViewState var text: String?
    @ViewState var image: UIImage?

    func observeTextAndImage() {
        $text.map(from: textField, \.text)
        $image.apply(into: imageView, \.image)
    }
}
```

The rest are the same just like basic bonding.

### Partial Bonding

Partial bonding is when you just want the state is just read the value from UI but cannot do any assignment. To do partial bonding, you could just call `partialBonding` method:

```swift
class MyClass {

    var textField: UITextField = .init()

    @ViewState var text: String?

    func observeText() {
        $text.bonding(with: textField, \.text)
            .observe(observer: self)
            .delayMultipleSetTrigger(by: 1)
            .didSet(then: { observer, changes in
                // do something with changes
            })
    }
}
```

It will change the `text` when the `textField.text` change, but it will not change `textField.text` if you assign any value into the `text`. The rest are the same with basic bonding.

### Bonding When Planing
Bonding can be occurs when planing. To read more about Artisan Plan read [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Plan). You could apply or map during planning. you just need to call `apply` or `map` method:

```swift
class MyClass: UIViewController {

    var textField: UITextField = .init()
    var imageView: UIImageView = .init()

    @ViewState var text: String?
    @ViewState var image: UIImage?

    func planing() {
        planContent { plan in
            plan.fit(textField)
                .at(.fullTop, of: .parent)
                .map(\.text, into: $text)
            plan.fit(imageView)
                .at(.fullBottom, of: .parent)
                .height(equalTo(120))
                .apply(\.image, from: $image)
        }
    }
}
```
The above example will be plan `textField` and map its text into `text` state, and then plan `imageView` and apply its image with `image` state.