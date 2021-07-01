# Artisan Extra Features
Artisan have many extra features which are:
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

* **var sections: [UITableView.Section]**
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
* `UITableView.Section` which have nothing other than section distinctIdentifier and its content.
* `UITableView.TitledSection` which is titled section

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
let sections: [UITableView.Section] = []
sections.append(UITableView.Section(distinctIdentifier: "first-section", cells: someCells))
sections.append(UITableView.TitledSection(title: "second" ,distinctIdentifier: "second-section", cells: someOtherCells))
tableView.mediator.whenDidReloadCells(then { _ in
    print("table reloaded")
})
tableView.mediator.reloadStrategy = .reloadArrangementDifferenceAndRefresh
// will automatically reload table
tableView.mediator.sections = sections
```

### UICollectionView Mediator
UICollectionView.Mediator have some properties and method that you could use:

* **var sections: [UICollectionView.Section]**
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
* `UICollectionView.Section` which have nothing other than section distinctIdentifier and its content.
* `UICollectionView.SupplementedSection` which section with optional header and footer which both is `CollectionCellMediator`

`CellReloadStrategy` is the same as the one in the `UITableView.Mediator`. The default value is `reloadArrangementDifference`

`func whenDidReloadCells(then: ((Bool) -> Void)?)` is the same with the one in the `UITableView.Mediator`

Example:

```swift
let sections: [UICollectionView.Section] = []
sections.append(UICollectionView.Section(distinctIdentifier: "first-section", cells: someCells))
sections.append(UICollectionView.SupplementedSection(header: someHeader ,distinctIdentifier: "second-section", cells: someOtherCells))
collectionView.mediator.whenDidReloadCells(then { _ in
    print("table reloaded")
})
collectionView.mediator.reloadStrategy = .reloadArrangementDifferenceAndRefresh
// will automatically reload collection
collectionView.mediator.sections = sections
```

### UICollectionView and UITableView Mediator Shortcuts

UITableView and UICollectionView have some shortcut to access mediator properties and method. For table:
* `var sections: [UITableView.Section]` shortcuts of `mediator.sections`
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
    UITableView.Section(distinctIdentifier: "first-section", cells: someCells)
]
tableView.mediator.sections = sections
```

you could just do this:

```swift
tableView.cells = someCells
```

***

## Table and Collection Cells Builder

Sometimes you have different types of cells inside your multi-sectioned table or collection. It will be a pain if you use append and compactMap for every different type of cell. In those cases, there is a Cell builder to simplified cell creation. There are two Cell builders available:

* **TableCellBuilder** to build sectioned cells for `UITableView`
* **CollectionCellBuilder** to build sectioned cells for `UICollectionView`

both have same builder method: 
* `func next<Mediator, Item>(mediator mediatorType: Mediator.Type, fromItems items: [Item], _ builder: (inout Mediator, Item) -> Void) -> Builder`
* `func next<Mediator, Item>(mediator mediatorType: Mediator.Type, fromItem item: Item, _ builder: (inout Mediator, Item) -> Void) -> Builder`
* `func next<Mediator>(mediator mediatorType: Mediator.Type, count: Int, _ builder: (inout Mediator, Int) -> Void) -> Builder`

can be used when you want to create `Cell` from the `Mediator` generic param.

if you don't have mediator for the cell:
* `func next<Cell, Item>(cell cellType: Cell.Type, fromItems items: [Item], _ builder: (inout Cell, Item) -> Void) -> Builder`
* `func next<Cell, Item>(cell cellType: Cell.Type, fromItem item: Item, _ builder: (inout Cell, Item) -> Void) -> Builder`
* `func next<Cell>(cell cellType: Cell.Type, count: Int, _ builder: (inout Cell, Int) -> Void) -> Builder`

can be used when you want to create `Cell` from its `Type`

if you want to put space:
* `func nextEmptyCell(with preferedHeight: CGFloat, _ builder: ((UITableViewCell) -> Void)?) -> Builder`

can be used to add empty transparent cells in UITableView

* `func nextEmptyCell(with preferedSize: CGSize, _ builder: ((UICollectionViewCell) -> Void)?) -> Builder`

can be used to add empty transparent cells in UICollectionView

for creating section:
* `func nextSection(_ section: Section = .init()) -> Builder`
* `func nextSection(_ sectionId: String) -> Builder`

after those methods are called, any cells added will be added to that section.

after the creation is complete, you could call `build()`:
* `func build() -> [Section]`

Example:

```swift
var searchHistory = getSearchHistoryModels()
var similarKeywords = getSimilarKeywordModels()
var promotedResults = getPromotedResultModels()
var searchResults = getSearchResultModels()
tableView.sections = TableCellBuilder(section: UITableView.TitledSection(title: "Keyword", identifier: "history"))
    .next(mediator: SimilarKeywordCellVM.self, fromItems: similarKeywords) { mediator, history in
        mediator.keyword = history
    }
    .next(mediator: KeywordCellVM.self, fromItems: searchHistory) { mediator, history in
        mediator.keyword = history
    }.nextSection(UITableView.TitledSection(title: "Search Results", identifier: "results"))
    .next(mediator: PromotedResultCellVM.self, fromItems: promotedResults) { mediator, item in
        mediator.item = item
    }
    .next(mediator: ResultCellVM.self, fromItems: searchResults) { mediator, item in
        mediator.item = item
    }.build()
```

at above example, tableView will have 2 section which are _Keyword_ section with `SimilarKeywordCellVM` and `KeywordCellVM`, and _Search Results_ section with `PromotedResultCellVM` and `ResultCellVM`. It could be represented by pseudo hierarchial section below:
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

The closure is wrapped using `UIControlClosure` object. This object then will be set as an associated object to the `UIControl` with keys related to the event. Since its association is related to a unique key, the closure will be replaced if new closure for the same event is assigned. So, if multiple observers is required for that event, it’s not a recommended solution. Example:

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