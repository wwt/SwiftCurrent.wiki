DynamicWorkflow is designed for non-linear user flows that are subject to change. If your app has simple linear flows that don't change then you're probably better off using the standard model Apple suggests.

### What does it do well?
Workflow is really good at enabling you to reuse and reorder views on a whim. It's great for flows that are complicated and subject to change. In the example app we look at a fake food ordering app. It has several screens:
Locations Picker -> Pickup or Delivery -> Menu Selection -> Food Selection -> Review Order

For the purposes of the example we can assume every screen except "Food Selection" and "Review" can be skipped.
Locations Picker: If we know your GPS coordinate we can find the nearest location to you, and use it.
Pickup or Delivery: If the chosen location only supports one of these options, we can automatically pick that one
Menu Selection: If the chosen location does not have a catering menu, we can automatically select the regular menu
Food Selection: This part there's no getting around, you have to pick what you want to eat
Review Order: If you change your mind, or the automated choices are not right for you, then you should be able to edit any piece of this. But editing one part can have wide-ranging consequences.

Imagine on the review screen you edited your location, but the new location you chose makes some of your other choices invalid. For example if your new location doesn't have the food you chose, well then you'll need to pick your food again.

Solving this with segues or with SwiftUI would be very complicated. Solving it with workflow is significantly easier:

```swift
        launchInto([
            LocationsViewController.self,
            PickupOrDeliveryViewController.self,
            MenuSelectionViewController.self,
            FoodSelectionViewController.self,
            ReviewOrderViewController.self,
        ], args: locations, withLaunchStyle: .navigationStack)
```

DONE! Okay...there's more logic at the view controller level, but after some front loaded effort it really does become trivial. What if our designers decide that it would make more sense to have them select the menu type before selecting pickup or delivery?

```swift
        launchInto([
            LocationsViewController.self,
            MenuSelectionViewController.self,
            PickupOrDeliveryViewController.self, //this line moved down
            FoodSelectionViewController.self,
            ReviewOrderViewController.self,
        ], args: locations, withLaunchStyle: .navigationStack)
```

DONE! Our view controllers are designed to be used from any flow, so moving them around isn't a problem.


### Why wouldn't I just use segues?
So the intrinsic problem here is that most ways of presenting views in iOS require knowledge of what is coming next. A segue has to know where it's going to, and things like the edit functionality mentioned above get very complicated. To design segues that accomplish the goals in the example above requires a lot of work, it's brittle and it's very difficult to rearrange items.

With Workflow the individual views are not aware of where they are in a flow and it doesn't matter. They're designed to be injected into any Workflow and thus responding to change is much, much easier.
