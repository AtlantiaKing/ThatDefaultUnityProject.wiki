# Summary

`FiniteStateMachine` or FSM for short is [a well known concept](https://en.wikipedia.org/wiki/Finite-state_machine). This is a basic foundation for the implementation of one. There is a `State` base class that you can override. The `OnHandle` class is generic to allow any kind of data to be passable. The `Blackboard` that is part of the `BehaviorTree` system is recommended.

# When to use

This is an alternative to `BehaviorTree`, so you can also construct a flexible, decoupled and reusable form of game AI or decision making for a system inside your game. This can also be used in various other use cases, for example an animation system.
 
# How to use

All code is inside the `that.FSM` namespace.

Start with implementing your start state by inheriting from `that.FSM.State`. `OnHandle` is where you transition to other states, either return `new OtherStateThatYouImplemented()` or return an already cached pointer inside the object you're operating from. You can pass data in the constructor of the state or through the `OnHandle` parameter.

On the object, create a `FiniteStateMachine` and use the starting state as parameter. Run the `FiniteStateMachine.Update` whenever you want the behaviour to run.

### Example

In progress...