# Artisan Mediator
Artisan Mediator is the ViewModel in MVVM Architecture in Artisan. You should read about [Artisan Fragment](https://github.com/nayanda1/Artisan/wiki/Artisan-Fragment) and [`Artisan Bonding](https://github.com/nayanda1/Artisan/wiki/Artisan-Bonding) before you read this further.

This page is divided into 2 section which all have subsections:

* **[View Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#view-mediator)**
> * **[Mediator Bonding](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#mediator-bonding)**
> * **[UIViewController Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#uiviewcontroller-mediator)**
> * **[UIView Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#uiview-mediator)**
> * **[ObservableView](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#observableview)**
> * **[After Planning Routine](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#after-planning-routine)**
* **[Cell Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#cell-mediator)**
> * **[TableViewCell Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#tableviewcell-mediator)**
> * **[CollectionViewCell Mediator](https://github.com/nayanda1/Artisan/wiki/Artisan-Mediator-AKA-View-Model#collectionviewcell-mediator)**

***

## View Mediator

`ViewMediator` is the base class for MVVM `ViewModel` in Artisan. its declared like this:

**open class ViewMediator<View: NSObject>: NSObject, BondableMediator**

the View generic parameter could be assign with any `NSObject` but it better be assigned with `Fragment` or `UIViewController` to get most of its feature. It designed to be where the two way binding and all business logic happen.

### Mediator Bonding

`ViewMediator` can be bond with `View` by using `apply(to:)` and `map(from:)` methods:
* `apply(from:)` will assign the current value from UI Data to ViewState during bonding
* `map(to:)` will assign the current value from ViewState to UI Data during bonding

both of those method will eventually call this method:

**func bonding(with view: View)**

which where the ViewState and View UI Data bonded.

```swift
class TitledImageVM: ViewMediator<TitledImage> {
    @ViewState var image: UIImage?
    @ViewState var title: String?
    
    override func bonding(with view: TitledImage) {
        super.bonding(with: view)
        $image.bonding(with: view.imageView, \.image)
        $title.bonding(with: view.titleLabel, \.text)
    }
}
```

The `ViewState` will know that `bonding(with:)` is called from `apply(from:)`, `map(to:)` or directly. You could also override this method:
* `func didInit()` which will be called after `init()`
* `func willApplying(_ view: View)` which will be called if `apply(from:)` is called before `bonding(with:)` is called
* `func didApplying(_ view: View)` which will be called if `apply(from:)` is called after `bonding(with:)` is called
* `func mediatorWillMapped(from view: View)` which will be called if `map(to:)` is called before `bonding(with:)` is called
* `func mediatorDidMapped(from view: View)` which will be called if `map(to:)` is called after `bonding(with:)` is called

The lifecycle could be described by diagram below:

![](https://github.com/nayanda1/Artisan/blob/main/ViewMediator_lifecycle.png)

Once the `View` is bond with `ViewMediator` you could get the `View` from `ViewMediator` by calling `view` or get mediator from `View` by calling `mediator`:

```swift
class TitledImage: UIView, Fragment {
    lazy var imageView: UIImageView = .init()
    lazy var titleLabel: UILabel = .init()
    
    override func planContent(_ plan: InsertablePlan) {
        plan.fit(imageView)
            .at(.fullTop, .equalTo(8), to: .parent)
        plan.fit(titleLabel)
            .at(.bottomOf(banner), .equalTo(8))
            .at(.fullBottom, .equalTo(8), to: .parent)
    }

    func set(url: URL) {
        (getMediator() as? TitledImageVM)?.set(url: url)
    }
}

class TitledImageVM: ViewMediator<TitledImage> {
    @ViewState var image: UIImage?
    @ViewState var title: String?

    var imageService: ImageService = .default
    
    override func bonding(with view: TitledImage) {
        super.bonding(with: view)
        $image.bonding(with: view.imageView, \.image)
        $title.bonding(with: view.titleLabel, \.text)
    }

    func set(url: URL) {
        imageService(get: url) { [weak self] image in
            self?.view?.imageView.image = image
        }
    }
}
```

At that example, `TitledImageVM` can access `TitledImage` by calling `view` and `TitledImage` can access `TitledImageVM` by call `getMediator()`. both would return nil if both is not bonded

Bonding could be obsolete on this occasion:
* `View` is bond with another `ViewMediator` since `View` could only bond with one `ViewMediator`
* `removeBond()` is called from mediator
* mediator is deinitialised by ARC

In those case, you could override this method to do something when that happened:
* `func willLoosingBond(with view: View?)` which will be called if mediator will be loosing bond with `View`
* `func didLoosingBond(with view: View?)` which will be called after mediator loosing bond with `View`

### UIViewController Mediator

You could use basic `ViewMediator` to create `ViewModel` for any `UIViewController`:

```swift
class SearchScreen: UIViewController {
    ...
    ...
    ...
}

class SearchScreenVM: ViewMediator<SearchScreen> {
    ...
    ...
    ...

    @ViewState var searchPhrase: String?
    
    override func bonding(with view: EventSearchScreen) {
        super.bonding(with: view)
        $searchPhrase.bonding(with: view.searchBar, \.text)
            .observe(observer: self)
            .delayMultipleSetTrigger(by: .fastest)
            .didSet(thenCall: EventSearchScreenVM.search(for:))
    }

    ...
    ...
    ...
}
```

Just do apply (or map) when you want to show the `UIViewController`

```swift
func routeToSearch(from origin: UIViewController) {
    let screen = SearchScreen()
    let mediator = SearchScreenVM()
    mediator.apply(to: screen)
    origin.present(screen, animated: true, completion: nil)
}
```

### UIView Mediator

You could use basic `ViewMediator` to create `ViewModel` for any `UIView`:

```swift
class TitledImage: UIView, Fragment {
    ...
    ...
    ...
}

class TitledImageVM: ViewMediator<TitledImage> {
    @ViewState var image: UIImage?
    @ViewState var title: String?
    
    override func bonding(with view: TitledImage) {
        super.bonding(with: view)
        $image.bonding(with: view.imageView, \.image)
        $title.bonding(with: view.titleLabel, \.text)
    }

    ...
    ...
    ...
}
```

Just do apply (or map) when you want to bind the `UIView`

```swift
let view = TitledImage()
let mediator = TitledImageVM()
mediator.apply(to: screen)
```

### ObservableView

There is one protocol that give `View` the ability to auto cast `ViewMediator` into `Observer` protocol:

```swift
public protocol ObservableView {
    associatedtype Observer
    var observer: Observer? { get }
}
```

Example:

```swift
protocol SearchScreenObserver {
    func didTap(_ tableView: UITableView, cell: UITableViewCell, at indexPath: IndexPath)
}

class SearchScreen: UIViewController, ObservableView {
    typealias Observer = SearchScreenObserver
    ...
    ...
    ...
}

extension SearchScreen: UITableViewDelegate {
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        tableView.deselectRow(at: indexPath, animated: true)
        guard let cell = tableView.cellForRow(at: indexPath) else {
            return
        }
        observer?.didTap(tableView, cell: cell, at: indexPath)
    }
}

// the mediator
class SearchScreenVM: ViewMediator<EventSearchScreen> {
    ...
    ...
    ...
}

extension SearchScreenVM: SearchScreenObserver {
    func didTap(_ tableView: UITableView, cell: UITableViewCell, at indexPath: IndexPath) {
        // do something
        ...
        ...
        ...
    }
} 
```

On the example above, as long as the bonded mediator of `SearchScreen` is implement `SearchScreenObserver`, it will be implicitly cast as `SearchScreenObserver` every time `SearchScreen` call `observer`

### After Planning Routine

All `UIView` and `UIViewController` are implement PlanCompatible:

```swift
public protocol PlanCompatible {
    var afterPlanningRoutine: AfterPlanningRoutine { get }
}
```

where `afterPlanningRoutine` is enumeration that will determine what should `View` do after doing any planning with bonded `ViewMediator`:
* **autoApply** which will call mediator's `apply(to:)` method after every planning if already bonded
* **autoMapped** which will call mediator's `map(from:)` method after every planning if already bonded
* **none** which will do nothing after every planning

the default value of `afterPlanningRoutine` is `autoApply` for `UIViewController` and `none` for `UIView`. You could override that variable to change the behavior: 

```swift
class TitledImage: UIView, Fragment {

    override var afterPlanningRoutine: AfterPlanningRoutine { .autoApply }

    ...
    ...
    ...
}
```

***

## Cell Mediator

Same like `ViewMediator`, `CellMediator` give extra features which utilized Mediator as UI Data for Cell reused. It have extra useful property which is **var cellIdentifier: AnyHashable** which could be used when doing reload to determine that the Cell need to be inserted, removed or refreshed. default value of `cellIdentifier` is random string. `CellMediator` will always use apply instead of map if automatically bonded with cell.

### TableCell Mediator
`TableCellMediator` is the base ViewMediator for UITableViewCell:

```swift
class KeywordCellVM: TableCellMediator<KeywordCell> {
    @ViewState var keyword: String?
    override func bonding(with view: KeywordCell) {
        super.bonding(with: view)
        $keyword.bonding(with: view.keywordLabel, \.text)
            .observe(observer: self)
            .didSet(then: { observer, changes in
                observer.cellIdentifier = changes.new ?? .randomString()
            }
    }
}
```

Since the `TableCellMediator` have generic `UITableViewCell` parameter, it could be auto registered for `UITableView` and could be reused automatically for the same `UITableViewCell`. All you need to do is assign the mediators into `UITableView`:

```swift
var keywords: [String] = ["some", "other", "keyword"]
tableView.cells = keywords.compactMap {
    let cellVM = KeywordCellVM()
    cellVM.keyword = $0
    return cellVM
}
```

At the above example, the `tableView` will be reload the data with `KeywordCell` and will apply `KeywordCellVM` for each cell. You don't even need to provide dataSource or call `tableView.reloadData()`. You could read more about this mechanism [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Extra-Features#uitableview-and-uicollectionview-default-data-source).

### CollectionCell Mediator
`TableViewCellMediator` is the base ViewMediator for UITableViewCell:

```swift
class ImageCellVM: CollectionCellMediator<ImageCell> {
    @ViewState var image: UIImage?
    override func bonding(with view: ImageCell) {
        super.bonding(with: view)
        $image.bonding(with: view.imageView, \.text)
    }
}
```

Since the `CollectionCellMediator` have generic `UICollectionViewCell` parameter, it could be auto registered for `UICollectionView` and could be reused automatically for the same `UICollectionViewCell`. All you need to do is assign the mediators into `UICollectionView`:

```swift
var images: [UIImage] = getSomeImages()
collectionView.cells = images.compactMap {
    let cellVM = ImageCellVM()
    cellVM.cellIdentifier = $0
    cellVM.image = $0
    return cellVM
}
```

At the above example, the `collectionView` will be reload the data with `ImageCell` and will apply `ImageCellVM` for each cell. You don't even need to provide dataSource or call `collectionView.reloadData()`. You could read more about this mechanism [here](https://github.com/nayanda1/Artisan/wiki/Artisan-Extra-Features#uitableview-and-uicollectionview-default-data-source).