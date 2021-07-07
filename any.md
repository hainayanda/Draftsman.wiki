# Welcome to the Draftsman wiki!

This wiki is divided into 3 parts:
* **[Introduction](https://github.com/nayanda1/Draftsman/wiki#introduction)**
* **[Draftsman Plan using result builder](https://github.com/nayanda1/Draftsman/wiki#draftsman-plan-using-result-builder---repo-page)** - [_wiki page_](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-result-builder)
* **[Draftsman Plan using closure](https://github.com/nayanda1/Draftsman/wiki#draftsman-plan-using-closure---wiki-page)** - [_wiki page_](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-closure)

## Introduction
Draftsman is created as a complement of `UIKit` so it could be used with a more modern approach. 

Some problems which Draftsman try to eliminate are:
* many of Storyboard problem
* UI change difficulties with XIB and Storyboard
* debug difficulties with XIB and Storyboard

Some features which Artisan provide are:
* DSL UI layouting based on AutoLayout
* Declarative UI layouting based on AutoLayout
* Base for Atomic UI components

***

## Draftsman Plan using result builder - [_wiki page_](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-result-builder)
Draftsman Plan is a Draftsman way to build a `NSLayoutConstraints`. Draftsman Plan can be build using Swift Result builder for a more Declarative approach

Instead of doing this:

```swift
class MyViewController: UIViewController {

    lazy var myView: UIView = getViewFromSomewhere()

    override func viewDidLoad() {
        super.viewDidLoad()
        myView.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(myView)
        NSLayoutConstraint.activate([
            myView.topAnchor.constraint(equalTo: view.topAnchor),
            myView.leftAnchor.constraint(equalTo: view.leftAnchor),
            myView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
            myView.rightAnchor.constraint(equalTo: view.rightAnchor)
        ])
    }

}
```

We could do this:

```swift
class MyViewController: UIViewController, Schemable {

    lazy var myView: UIView = getViewFromSomewhere()

    @PlannedScheme
    var viewPlan: ViewPlan {
        myView.plan
            .top(.equal, to: .parent)
            .left(.equal, to: .parent)
            .bottom(.equal, to: .parent)
            .right(.equal, to: .parent)
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        applyScheme()
    }

}
```

or even shorter:

```swift
class MyViewController: UIViewController {

    lazy var myView: UIView = getViewFromSomewhere()

    @PlannedScheme
    var viewPlan: ViewPlan {
        myView.plan
            .edges(.equal, to: .parent)
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        applyScheme()
    }

}
```

you could read more about Draftsman Plan using result builder [here](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-result-builder)

***

## Draftsman Plan using closure - [_wiki page_](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-closure)

If you prefer to use closure to layouting, Draftsman has a better approach too.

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

you could read more about Draftsman Plan using closure [here](https://github.com/nayanda1/Draftsman/wiki/Draftsman-Plan-using-closure)

***