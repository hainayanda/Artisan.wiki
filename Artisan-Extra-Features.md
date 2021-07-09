# Artisan Extra Features
Artisan has many extra features which are:
* **[UITableView and UICollectionView default Data Source](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uitableview-and-uicollectionview-default-Data-Source)**
> * **[UITableView Mediator](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uitableview-mediator)**
> * **[UICollectionView Mediator](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uicollectionview-mediator)**
> * **[UICollectionView and UITableView Mediator Shortcuts](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uicollectionview-and-uitableview-mediator-shortcuts)**
* **[Table and Collection Cells Builder](https://github.com/nayanda1/Artisan-Extra-Features/wiki#table-and-collection-cells-builder)**
* **[Text Compatible](https://github.com/nayanda1/Artisan-Extra-Features/wiki#text-compatible)**
* **[Image Compatible](https://github.com/nayanda1/Artisan-Extra-Features/wiki#image-compatible)**
* **[UIControl Event Closure](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uicontrol-event-closure)**
* **[UIButton Tapped Closure](https://github.com/nayanda1/Artisan-Extra-Features/wiki#uibutton-tapped-closure)**
* **[Buildable](https://github.com/nayanda1/Artisan-Extra-Features/wiki#buildable)**

***

## UITableView and UICollectionView default Data Source

`UITableView` and `UICollectionView` have default mediator which acts as `dataSource` for them. You could access to those mediator like by call `mediator` which will return `UITableView.Mediator` for `UITableView` and `UICollectionView.Mediator` for `UICollectionView`.

### UITableView Mediator

UITableView.Mediator have some properties and method that you could use:

* **var sections: [TableSection]**
* **var animationSet: UITableView.AnimationSet**
* **var reloadStrategy: CellReloadStrategy**
* **func whenDidReloadCells(then: ((Bool) -> Void)?)**

`Section` is the data of the table content. It will be used for `UITableViewDataSource` implementation in mediator:

```swift
open class Section: Distinctable, Equatable {
    public var index: String?
    public var cells: [TableCellMediator]
    public var cellCount: Int { cells.count }
    public var distinctIdentifier: AnyHashable
    
    ...
    ...
}
```

It contains an array of `TableCellMediator` which will be used as a cell view model and cell generator in that section. The distinctIdentifier will be used every time tableView is reload to check is the section is new, removed, or just need reload. `index` will be used as `func sectionIndexTitles(for tableView: UITableView) -> [String]?` DataSource implementation. You could leave the index nil if you don't want to show the index at the table.
There are 2 types of Section:
* `TableSection` which have nothing other than section distinctIdentifier and its content.
* `TableTitledSection` which is titled section

`UITableView.AnimationSet` is the animation of the table when reload:

```swift
public struct AnimationSet {
    public let insertRowAnimation: UITableView.RowAnimation
    public let reloadRowAnimation: UITableView.RowAnimation
    public let deleteRowAnimation: UITableView.RowAnimation
    public let insertSectionAnimation: UITableView.RowAnimation
    public let deleteSectionAnimation: UITableView.RowAnimation
}
```

It will be used every reload as its animation set. the default value are:
* for `insertRowAnimation` is **`.left`**
* for `reloadRowAnimation` is **`.fade`**
* for `deleteRowAnimation` is **`.left`**
* for `insertSectionAnimation` is **`.top`**
* for `deleteSectionAnimation` is **`.top`**

`CellReloadStrategy` is an enumeration that will determine what kind of reload will be used:
* **reloadAll** which means, every time the sections need reload, it will just do `reloadData()`
* **reloadArrangementDifference** which means the table will check new, removed, and moved cells or sections and do the updates according to that
* **reloadArrangementDifferenceAndRefresh** same like **reloadArrangementDifference**, but it will do reload too for the cell which not removed

The default value is `reloadArrangementDifference`

The mediator will use a cell's distinctIdentifier to check whether the cell is new, removed, or moved. It will use Section distinctIdentifier for the same purpose. So it will be better if you give that distinctIdentifier something unique.

`func whenDidReloadCells(then: ((Bool) -> Void)?)` could be used to assign closure that will be run after every reload. `Bool` value will be false if the reload is fail.

Example:

```swift
let sections: [TableSection] = []
sections.append(TableSection(identifier: "first-section", cells: someCells))
sections.append(TableTitledSection(title: "second" ,identifier: "second-section", cells: someOtherCells))
tableView.mediator.whenDidReloadCells(then { _ in
    print("table reloaded")
})
tableView.mediator.reloadStrategy = .reloadArrangementDifferenceAndRefresh
// will automatically reload table
tableView.mediator.sections = sections
```

### UICollectionView Mediator
UICollectionView.Mediator have some properties and method that you could use:

* **var sections: [CollectionSection]**
* **var reloadStrategy: CellReloadStrategy**
* **func whenDidReloadCells(then: ((Bool) -> Void)?)**

`Section` is the data of the table content. It will be used for `UICollectionViewDataSource` implementation in mediator:

```swift
open class Section: Distinctable, Equatable {
    public var cells: [CollectionCellMediator]
    public var cellCount: Int { cells.count }
    public var distinctIdentifier: AnyHashable
    
    ...
    ...
}
```

It contains an array of `CollectionCellMediator` which will be used as cell view model and cell generator in that section. The distinctIdentifier will be used every time collectionView is reloading to check if the section is new, removed, or just needs to reload.
There are 2 types of Sections:
* `CollectionViewSection` which has nothing other than section distinctIdentifier and its content.
* `CollectionSupplementedSection` which section with optional header and footer which both is `CollectionCellMediator`

`CellReloadStrategy` is the same as the one in the `UITableView.Mediator`. The default value is `reloadArrangementDifference`

`func whenDidReloadCells(then: ((Bool) -> Void)?)` is the same with the one in the `UITableView.Mediator`

Example:

```swift
let sections: [CollectionSection] = []
sections.append(CollectionSection(identifier: "first-section", cells: someCells))
sections.append(CollectionSupplementedSection(header: someHeader ,identifier: "second-section", cells: someOtherCells))
collectionView.mediator.whenDidReloadCells(then { _ in
    print("table reloaded")
})
collectionView.mediator.reloadStrategy = .reloadArrangementDifferenceAndRefresh
// will automatically reload collection
collectionView.mediator.sections = sections
```

### UICollectionView and UITableView Mediator Shortcuts

UITableView and UICollectionView have some shortcuts to access mediator properties and methods. For table:
* `var sections: [TableSection]` shortcuts of `mediator.sections`
* `var cells: [TableCellMediator]` shortcuts of `mediator.sections.first.cells` for single section table. It will automatically create section on set.
* `var animationSet: UITableView..AnimationSet` shortcuts of `mediator.animationSet`
* `var reloadStrategy: CellReloadStrategy` shortcuts of `mediator.reloadStrategy`
* `func whenDidReloadCells(then: ((Bool) -> Void)?)` shortcuts of `mediator.whenDidReloadCells(then:)`

For collection:
* `var sections: [UICollectionView.Section]` shortcuts of `mediator.sections`
* `var cells: [CollectionCellMediator]` shortcuts of `mediator.sections.first.cells` for single section table. It will automatically create section on set.
* `var reloadStrategy: CellReloadStrategy` shortcuts of `mediator.reloadStrategy`
* `func whenDidReloadCells(then: ((Bool) -> Void)?)` shortcuts of `mediator.whenDidReloadCells(then:)`

so instead of doing this for one sectioned table:

```swift
let sections: [UITableView.Section] = [
    TableSection(identifier: "first-section", cells: someCells)
]
tableView.mediator.sections = sections
```

you could just do this:

```swift
tableView.cells = someCells
```

***

## Table and Collection Cells Builder

Sometimes you have different types of cells inside your multi-sectioned table or collection. It will be a pain if you use append and compactMap for every different type of cell. In those cases you can use Declarative approach to reload the cell:
Example:

```swift
var suggestion1 = getSuggestion1Model()
var suggestion2 = getSuggestion1Model()
var searchHistory = getSearchHistoryModels()
var similarKeywords = getSimilarKeywordModels()
var promotedResults = getPromotedResultModels()
var searchResults = getSearchResultModels()

tableView.reloadWith {
    ItemToTableCell(items: [suggestion1, suggestion2], to: SuggestionCell.self) { cell, suggestion in
        cell.apply(suggestion: suggestion)
    }
    TableTitledSection(title: "Keyword", identifier: "history") {
        ItemToTableMediator(items: similarKeywords, to: SimilarKeywordCellVM.self) { mediator, history in
            mediator.keyword = history
        }
        ItemToTableMediator(items: searchHistory, to: KeywordCellVM.self) { mediator, history in
            mediator.keyword = history
        }
    }
    TableTitledSection(title: "Search Results", identifier: "results") {
        ItemToTableMediator(items: promotedResults, to: PromotedResultCellVM.self) { mediator, item in
            mediator.item = item
        }
        ItemToTableMediator(items: searchResults, to: ResultCellVM.self) { mediator, item in
            mediator.item = item
        }
    }
}
```

at above example, tableView will have 3 section which are the first one is _anonymous_ section with 2 `SuggestionCell`, _Keyword_ section with `SimilarKeywordCellVM` and `KeywordCellVM`, and _Search Results_ section with `PromotedResultCellVM` and `ResultCellVM`. It could be represented by pseudo hierarchial section below:

* **anonymouse** section
> * **SuggestionCell**
> * **SuggestionCell**
* **Keyword** section
> * **SimilarKeywordCellVM** cell
> * **...**
> * **...**
> * **SimilarKeywordCellVM** cell
> * **KeywordCellVM** cell
> * **...**
> * **...**
> * **KeywordCellVM** cell
* **Search Results** section
> * **PromotedResultCellVM** cell
> * **...**
> * **...**
> * **PromotedResultCellVM** cell
> * **ResultCellVM** cell
> * **...**
> * **...**
> * **ResultCellVM** cell

there are 5 types of Compatible for declarative approach:

* `Any Cell Mediator` can be passed
* `Any Section` can be passed
* `Any Cell` can be passed, but it will just use the Cell type and dequeue the cell not applied anything
* `ItemToTableCell` or `ItemToCollectionCell` which will dequeue the cell type and run its closure to apply the cell
* `ItemToTableMediator` or `ItemToCollectionMediator` which will use the mediator to dequeue the cell to apply its cell

If you pass the cell with no Section, it will group the cell in one section until there is an explicit section passed.

***

## UIControl Event Closure

Observing event in UIControl using closure could be done by passing event and closure in `whenDidTriggered` function:

```swift
// basic
// triggeringView is same as someControl
someControl.whenDidTriggered(by: .touchUpInside, do: { triggeringView in
  // do something when touchUpInside is triggered
})

// with method invoke
someControl.whenDidTriggered(by: .touchUpInside, invoke: self, method: MySelf.method)
```

The closure is wrapped using the `UIControlClosure` object. This object then will be set as an associated object to the `UIControl` with keys related to the event. Since its association is related to a unique key, the closure will be replaced if new closure for the same event is assigned. So, if multiple observers are required for that event, it’s not a recommended solution. Example:

```swift
someControl.whenDidTriggered(by: .touchUpInside, do: { triggeringView in
  print("from first closure observer")
})

someControl.whenDidTriggered(by: .touchUpInside, do: { triggeringView in
  print("from second closure observer")
})
```

output:
`from second closure observer`

In the example, the first closure is replaced by the second closure, so it will not be called.

But on the other hand, if you passed the object method, it will use a combination of objects, and events as the identifier, so if you add two listeners with different objects, both will be notified

***

## UIButton Tapped Closure

Same like UIControl, but it use `whenDidTapped` instead of `whenDidTriggered` and have `UIButton` parameter instead of `UIControl`:

```swift
// basic
// triggeringButton is same as someButton
someButton.whenDidTapped(do: { triggeringButton in
  // do something when touchUpInside is triggered
})

// with a weak observer and directly call the observer function
// Observer.method is the method in the observer
// the method should return Void and have UIButton as param
someControl.whenDidTapped(invoke: self, method: Observer.method)
```

***

## Buildable

Buildable is a protocol which ensures object could be created by the builder:
```swift
public protocol Buildable {
    init()
}
```

all UIView is already implemented Buildable. once the object is implement Buildable, you could do something like this:
```swift
var imageView: UIImageView = builder {
    $0.layer.cornerRadius = 8
    $0.clipsToBounds = true
    $0.contentMode = .scaleAspectFill
}
```

which is equal of:

```swift
var imageView = UIImageView()
imageView.layer.cornerRadius = 8
imageView.clipsToBounds = true
imageView.contentMode = .scaleAspectFill
```

or maybe something like this:
```swift
var titleLabel = builder(UILabel.self)
    .font(titleFont)
    .numberOfLines(1)
    .textAlignment(.left)
    .textColor(.black)
    .build()
```

which is equal of:
```swift
var titleLabel = UILabel()
titleLabel.font = titleFont
titleLabel.numberOfLines = 1
titleLabel.textAlignment = .left
titleLabel.textColor = .black
```

even the object that not impelement Buildable, but you should initialize manually:

```swift
var someObject = builder(SomeClass())
    .string("some")
    .number(1)
    .build()

var someOtherObject = build(SomeClass()) {
    $0.string = "some"
    $0.number = 1
}
```