# Welcome to the Artisan wiki!

This wiki is divided into 5 part:
* **[Introduction](https://github.com/nayanda1/Artisan/wiki#introduction)**
* **[Artisan Plan](https://github.com/nayanda1/Artisan/wiki#artisan-plan)**
* **[Artisan Bonding](https://github.com/nayanda1/Artisan/wiki#artisan-bonding)**
* **[Artisan Mediator AKA ViewModel](https://github.com/nayanda1/Artisan/wiki#artisan-mediator-aka-viewmodel)**
* **[Tutorial](https://github.com/nayanda1/Artisan/wiki#tutorial)**
* **[Class Reference](https://github.com/nayanda1/Artisan/wiki#class-reference)**

## Introduction
Artisan is created as a complement of UIKit so it could be used with more modern approach. 

Some problems which Artisan try to eliminate is:
* many of storyboard problem
* UI change difficulties with XIB and Storyboard
* debug difficulties with XIB and Storyboard

Some features which Artisan provide is:
* DSL UI layouting
* UI data binding
* base framework for MVVM architecture

## Artisan Plan
Artisan Plan is Artisan way to build a NSLayoutConstraints. 

Instead of doing this:

```swift
myView.translatesAutoresizingMaskIntoConstraints = false
view.addSubview(myView)
NSLayoutConstraint.activate([
    myView.topAnchor.constraint(equalTo: view.topAnchor),
    myView.leftAnchor.constraint(equalTo: view.leftAnchor),
    myView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
    myView.rightAnchor.constraint(equalTo: view.rightAnchor)
])
```

We could do this:

```swift
planContent { plan in
    plan.fit(myView)
        .top(.equal, to: .parent)
        .left(.equal, to: .parent)
        .bottom(.equal, to: .parent)
        .right(.equal, to: .parent)
}
```

or even shorter:

```swift
planContent { plan in
    plan.fit(myView)
        .edges(.equal, to: .parent)
}
```

you could read more about Artisan Plan mechanism here

## Artisan Bonding
Artisan Bonding is UI data binding mechanism that Artisan have. Lets say you have UISearchBar and want to bind the search phrase into String variable named searchPhrase:

```swift
class MyViewController: UIViewController {
    lazy var searchBar: UISearchBar = .init()

    var searchPhrase: String?
    
    ...
    ...
    ...
}
```

You could do this to make your searchPhrase always changing according to the searchBar.text and if you assign any text to searchPhrase, it will change searchBar.text too.

```swift
class MyViewController: UIViewController {
    lazy var searchBar: UISearchBar = .init()

    @ViewState var searchPhrase: String?
    
    func bindSearchPhrase() {
        $searchPhrase.bonding(with: searchBar, \.text)
    }

    ...
    ...
    ...
}
```

You can even observe the change and run something for every change:

```swift
class MyViewController: UIViewController {
    lazy var searchBar: UISearchBar = .init()

    @ViewState var searchPhrase: String?
    
    func bindSearchPhrase() {
        $searchPhrase.bonding(with: searchBar, \.text)
            .observe(observer: self)
            .didSet(thenCall: MyViewController.search(for:))
    }
    
    func searchPhraseDidChange(_ changes: Changes<String?>) {
        switch event.trigger {
            case .bond:
                print("from view")
            case .state:
                print("from state")
            case .invoked:
                print("invoked manually")
        }
        print(changes.old ?? "nil")
        print(changes.new ?? "nil")
    }
    ...
    ...
    ...
}
```

you could read more about Artisan Bonding mechanism here