# Welcome to the Artisan wiki!

This wiki is divided into 5 part:
* **[Introduction](https://github.com/nayanda1/Artisan/wiki#introduction)**
* **[Artisan Plan](https://github.com/nayanda1/Artisan/wiki#artisan-plan---wiki-page)** - [_repo page_](https://github.com/nayanda1/Draftsman)
* **[Artisan Bonding](https://github.com/nayanda1/Artisan/wiki#artisan-bonding---wiki-page)** - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding)
* **[Artisan Mediator AKA ViewModel](https://github.com/nayanda1/Artisan/wiki#artisan-mediator-aka-viewmodel---wiki-page)** - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model)
* **[Artisan Extra Features](https://github.com/nayanda1/Artisan/wiki#artisan-extra-features---wiki-page)** - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Extra-Features)
* **[Tutorial](https://github.com/nayanda1/Artisan/wiki#tutorial)**
* **[Reference](https://github.com/nayanda1/Artisan/wiki#reference)**

## Introduction
Artisan is created as a complement of `UIKit` so it could be used with more modern approach. 

Some problems which Artisan try to eliminate is:
* many of Storyboard problem
* UI change difficulties with XIB and Storyboard
* debug difficulties with XIB and Storyboard

Some features which Artisan provide is:
* DSL UI layouting
* UI data binding
* base framework for MVVM architecture

***

## Artisan Plan - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Plan)
Artisan Plan is Artisan way to build a `NSLayoutConstraints`. Its powered by [Draftsman](https://github.com/nayanda1/Draftsman)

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

you could read more about Artisan Plan mechanism at [Draftsman](https://github.com/nayanda1/Draftsman)

***

## Artisan Bonding - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding)
Artisan Bonding is UI data binding mechanism that Artisan have. Lets say you have `UISearchBar` and want to bind the search phrase into `String` variable named `searchPhrase`:

```swift
class MyViewController: UIViewController {
    lazy var searchBar: UISearchBar = .init()

    var searchPhrase: String?
    
    ...
    ...
    ...
}
```

You could do this to make your `searchPhrase` always changing according to the `searchBar.text` and if you assign any text to `searchPhrase`, it will change `searchBar.text` too.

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

you could read more about Artisan Bonding mechanism [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding)

***

## Artisan Mediator AKA ViewModel - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model)
Artisan Mediator is the base for View Model in MVVM Architecture that Artisan have. There are basically three type of abstract Mediator that you could use:
* ViewMediator<View>
* CollectionViewCellMediator<Cell>
* TableViewCellMediator<Cell>

Mediator have method that will be called every time this View Model bonded with any View. the method is `func bonding(with view: View)`. You could do Artisan Bond here, or anything every time View is bonded with this View Model:

```swift
class MyFragmentVM: ViewMediator<MyFragment> {
    @ViewState var image: UIImage?
    @ViewState var titleText: String?
    @ViewState var subTitleText: String?
    
    override func bonding(with view: MyFragment) {
        super.bonding(with: view)
        $image.bonding(with: view.image, \.image)
        $titleText.bonding(with: view.title, \.text)
        $subTitleText.bonding(with: view.subTitle, \.text)
    }
}
```

`ViewMediator` generic `View` could be matched with any `NSObject`, but it's better to matched it with any type of `UIViewController` or `UIView` which extends `Fragment`.
`CollectionViewCellMediator` generic `Cell` could be matched with any `UICollectionViewCell`, but it's better to matched it with `CollectionFragmentCell` which will give you more feature instead of using basic `UICollectionViewCell`.
`TableViewCellMediator` generic `Cell` could be matched with any `UITableViewCell`, but it's better to matched it with `TableFragmentCell` which will give you more feature instead of using basic `UITableViewCell`.
you could read more about Artisan Mediator [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model)

***

## Artisan Extra Features - [_wiki page_](https://github.com/nayanda1/Artisan/wiki/Artisan-Extra-Features)
Artisan have extra features which some are:
- UICollectionView default data source manager
- UITableView default data source manager
- Many UIKit extensions
- And more

You could read about all of this features [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Extra-Features)

***

## Tutorial
Coming soon

***

## Reference
Coming soon