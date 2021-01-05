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

`UITableView` and `UICollectionView` have default mediator which act as `dataSource` for them. You could access to those mediator like by call `mediator` which will return `UITableView.Mediator` for `UITableView` and `UICollectionView.Mediator` for `UICollectionView`.

### UITableView Mediator

UITableView.Mediator have some properties and method that you could use:

* **var sections: [UITableView.Section]**
* **var animationSet: UITableView.AnimationSet**
* **var reloadStrategy: CellReloadStrategy**
* **func whenDidReloadCells(then: ((Bool) -> Void)?)**

`Section` is the data of the table content. It will be used for `UITableViewDataSource` implementation in mediator:

```swift
open class Section: Identifiable, Equatable {
    public var index: String?
    public var cells: [TableCellMediator]
    public var cellCount: Int { cells.count }
    public var identifier: AnyHashable
    
    ...
    ...
}
```

It contains array of `TableCellMediator` which will be used as cell view model and cell generator in that section. The identifier will be used every time tableView is reload to check is the section is new, removed, or just need reload. `index` will be used as `func sectionIndexTitles(for tableView: UITableView) -> [String]?` dataSource implementation. You could leave the index nil if you don't want to show index at the table.
There are 2 types of Section:
* `UITableView.Section` which have nothing other than section identifier and its content.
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

`CellReloadStrategy` is enumeration which will determined what kind of reload will be used:
* **reloadAll** which means, every time the sections need reload, it will just do `reloadData()`
* **reloadArrangementDifference** which means the table will check new, removed and moved cells or sections and do the updates according to that
* **reloadArrangementDifferenceAndRefresh** same like **reloadArrangementDifference**, but it will do reload too for the cell which not removed

The default value is `reloadArrangementDifference`

The mediator will use cell cellIdentifier to check wether the cell is new, removed ore moved. It will use Section identifier for the same purpose. So it will be better if you give those identifier something unique.

`func whenDidReloadCells(then: ((Bool) -> Void)?)` could be used to assign closure that will be run after every reload. `Bool` value will be false if the reload is fail.

Example:

```swift
let sections: [UITableView.Section] = []
sections.append(UITableView.Section(identifier: "first-section", cells: someCells))
sections.append(UITableView.TitledSection(title: "second" ,identifier: "second-section", cells: someOtherCells))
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
open class Section: Identifiable, Equatable {
    public var cells: [CollectionCellMediator]
    public var cellCount: Int { cells.count }
    public var identifier: AnyHashable
    
    ...
    ...
}
```

It contains array of `CollectionCellMediator` which will be used as cell view model and cell generator in that section. The identifier will be used every time collectionView is reload to check is the section is new, removed, or just need reload.
There are 2 types of Section:
* `UICollectionView.Section` which have nothing other than section identifier and its content.
* `UICollectionView.SupplementedSection` which section with optional header and footer which both is `CollectionCellMediator`

`CellReloadStrategy` is the same with the one in the `UITableView.Mediator`. The default value is `reloadArrangementDifference`

`func whenDidReloadCells(then: ((Bool) -> Void)?)` is the same with the one in the `UITableView.Mediator`

Example:

```swift
let sections: [UICollectionView.Section] = []
sections.append(UICollectionView.Section(identifier: "first-section", cells: someCells))
sections.append(UICollectionView.SupplementedSection(header: someHeader ,identifier: "second-section", cells: someOtherCells))
collectionView.mediator.whenDidReloadCells(then { _ in
    print("table reloaded")
})
collectionView.mediator.reloadStrategy = .reloadArrangementDifferenceAndRefresh
// will automatically reload collection
collectionView.mediator.sections = sections
```

### UICollectionView and UITableView Mediator Shortcuts

***

## Table and Collection Cells Builder

***

## Text Compatible

***

## Image Compatible

***

## UIControl Event Closure

***

## UIButton Tapped Closure

***

## Buildable