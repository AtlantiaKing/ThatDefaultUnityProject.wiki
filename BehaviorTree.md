# Summary
BehaviorTree is a tree like structure of nodes. Some nodes are conditions, some are actions and some are a collection of nodes. The tree root executes it's only child. A sequence node will execute all it's child nodes until one returns a failed state which will result in the sequence failing. A selector node will execute all it's child nodes until one returns a successful state which will result in the selector succeeding. These are the building blocks of complex decision making.

# When to use
To construct a flexible, decoupled and reusable form of game AI or decision making for a system inside your game.

# How to use
All code is inside the `that.BT` namespace.

Start with making a `Blackboard`, you can initialise it with all data that it may contain.
Initialise the `BehaviorTree` with the initialised `Blackboard` and the root behavior (a `BehaviorSelector` or `BehaviorSequence` is advised) and save this `BehaviorTree` instance to an appropriate object.
Build up the root behavior with your behavior tree.
To execute the `BehaviorTree`, call `BehaviorTree.Update()`.

```cs
using UnityEngine;
using that.BT;

// EXAMPLE
class TestAI : MonoBehavior
{
	private BehaviorTree _behaviorTree;
	
	void Awake()
	{
		Blackboard blackboard = new Blackboard();
		blackboard.AddData("TestAI", default(TestAI));
		_behaviorTree = new BehaviorTree(blackboard, new BehaviorSequence(
			new()
			{
				new BehaviorConditional(IsEnemyAvailableToFollow),
				new BehaviorAction(FollowEnemy()
			}
		));
	}

        void FixedUpdate() // Recommended to execute AI on a fixed interval, would be even better to have a BT manager and decide on your own interval
        {
               _behaviorTree.Update();
        }

	public void SetTarget(Transform target) { // ... }

	public static bool IsEnemyAvailableToFollow() { //... }
	public static void FollowEnemy() { //... }
}
```