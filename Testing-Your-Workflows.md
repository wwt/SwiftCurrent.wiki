We all know that no library would be complete without a description of how to test it!

### Testing launching a workflow
During test runs *only* workflow broadcasts a notification when it's launched. You can create a "listener" for this notification to make sure a workflow was launched.

```swift
@testable import DynamicWorkflow

class WorkflowListener {
    var workflow:Workflow?
    var launchStyle:PresentationType?
    var args:Any?
    var launchedFrom:AnyFlowRepresentable?
    var onFinish:((Any?) -> Void)?
    init() {
        NotificationCenter.default.addObserver(self, selector: #selector(workflowLaunched(notification:)), name: .workflowLaunched, object: nil)
    }
    
    deinit {
        NotificationCenter.default.removeObserver(self)
    }
    
    @objc func workflowLaunched(notification: Notification) {
        let dict = notification.object as? [String:Any?]
        workflow = dict?["workflow"] as? Workflow
        launchStyle = dict?["style"] as? PresentationType
        onFinish = dict?["onFinish"] as? ((Any?) -> Void)
        launchedFrom = dict?["launchFrom"] as? AnyFlowRepresentable
        args = dict?["args"] as Any?
    }
}
```

Then you can create a function that feels like it's part of XCTest to use the listener:
```swift
func XCTAssertWorkflowLaunched(listener: WorkflowListener, expectedFlowRepresentables:[AnyFlowRepresentable.Type]) {
    XCTAssertNotNil(listener.workflow, "No workflow found")
    guard let workflow = listener.workflow, expectedFlowRepresentables.count == workflow.count else {
        XCTFail("workflow does not contain correct representables: \(String(describing: listener.workflow?.compactMap { String(describing: $0.value) }) )")
        return
    }
    XCTAssertEqual(workflow.compactMap { String(describing: $0.value) },
                   expectedFlowRepresentables.map { String(describing: $0) })
}
```

Putting it all together in a test (as seen in the example project):
```swift
    func testLaunchingMultiLocationWorkflow() {
        let listener = WorkflowListener()
        
        testViewController.launchMultiLocationWorkflow()
        
        XCTAssertWorkflowLaunched(listener: listener, expectedFlowRepresentables: [
            LocationsViewController.self,
            PickupOrDeliveryViewController.self,
            MenuSelectionViewController.self,
            FoodSelectionViewController.self,
            ReviewOrderViewController.self,
        ])
    }
```

### Testing a workflow was abandoned
This one is a bit easier, we can create our own presenter and see whether it receives a request to abandon the workflow:

```swift
@testable import DynamicWorkflow

class MockPresenter: Presenter {
    var abandonCalled = 0
    var lastWorkflow:Workflow?
    var lastAnimated:Bool?
    func abandon(_ workflow: Workflow, animated: Bool, onFinish: (() -> Void)?) {
        abandonCalled += 1
        lastWorkflow = workflow
        lastAnimated = animated
        onFinish?()
    }
    required init() { }
}
```

Then in our test it's just a matter of checking what our presenter reported:

```swift
//slimmed down example from the example project.
    func testSelectingDeliveryLaunchesWorkflowAndSetsSelectionOnOrder() {
        let listener = WorkflowListener()
            
        testViewController.selectDelivery()
        
        XCTAssertWorkflowLaunched(listener: listener, expectedFlowRepresentables: [
            EnterAddressViewController.self
        ])
        
        let mock = MockPresenter()
        listener.workflow?.applyPresenter(mock)
        
        listener.onFinish?()
        
        XCTAssertEqual(mock.abandonCalled, 1)
    }
```