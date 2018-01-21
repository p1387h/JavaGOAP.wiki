## How to use
In order to use this library the different components must be initialized. This can, as described in the overview, be done with the default implementations or with custom ones. What follows is an instruction set for both cases. This covers

- GoapAgent
- GoapPlanner
- GoapState
- GoapUnit
- GoapAction

### GoapAgent
The GoapAgent represents the main component of the library. Each agent represents a single Unit that is wrapped in a IGoapUnit-Wrapper and acting upon the provided World- / GoalStates as well as the possible GoapActions. A GoapAgent can either be initialized by using the default implementation of it (DefaultGoapAgent) or by extending it. Latter requires the user to provide a IGoapPlanner instance with which the action graphs are being generated. The former default implementation uses the DefaultGoapPlanner class.

#### Default implementation
```java
public class CustomGoapUnit extends GoapUnit {

    ...
    
}
```

```java
CustomGoapUnit customGoapUnit = new CustomGoapUnit(unit);
GoapAgent agent = new DefaultGoapAgent(customGoapUnit);
```

#### Custom implementation
Custom implementation using an own class extending the GoapAgent class. Can be used when using a custom planner for planning a Queue of GoapActions.

```java
public class CustomGoapAgent extends GoapAgent {

	public CustomGoapAgent(IGoapUnit assignedUnit) {
		super(assignedUnit);
	}

	@Override
	protected IGoapPlanner generatePlannerObject() {
		return new CustomGoapPlanner();
	}
}
```
```java
CustomGoapUnit customGoapUnit = new CustomGoapUnit(unit);
GoapAgent agent = new CustomGoapAgent(customGoapUnit);
```

### GoapPlanner
The GoapPlanner is used for generating a Queue of GoapActions that fulfill a certain GoalState. The state that is chosen depends on the available actions with their effects and preconditions as well as the WorldState. If the DefaultGoapAgent is used, the DefaultGoapPlanner is instantiated. Using a custom planner is possible by using a custom GoapAgent and returning a instance of a class implementing the IGoapPlanner interface.

#### Default implementation
The DefaultGoapAgent uses a DefaultGoapPlanner instance to plan each Queue of GoapActions. Generally it is advised to use this implementation as no further work must be done in order to use this library.

#### Custom implementation
A custom implementation can only be used together with a custom GoapAgent.

```java
public class CustomGoapPlanner implements IGoapPlanner {
	
	@Override
	public Queue<GoapAction> plan(IGoapUnit goapUnit) { ... }
	
}
```
```java
public class CustomGoapAgent extends GoapAgent {

	@Override
	protected IGoapPlanner generatePlannerObject() {
		return new CustomGoapPlanner();
	}
}
```

### GoapState
A GoapState can either be used to represent a World- or a GoalState. While the former does not care about the importance the latter does, since the planner usually sorts the GoalStates by their importance (higher = better). The different states can be adjusted and changed as desired since the GoapPlanner always uses the GoapUnit instance to access them and therefore always getting the newest ones. The GoapState for each individual element indicates:

- importance - the importance of the state, only used for sorting GoalStates
- effect -  the effect of each state, used for combining effects and preconditions in order to achieve a GoalState
- value -  the value (true or false) the effect holds

Some examples where these GoapStates are used are as follows:

```java
public class CustomGoapUnit extends GoapUnit {

    public CustomGoapUnit() {
        this.addWorldState(new GoapState(-1, "conditionOne", false));
        this.addWorldState(new GoapState(-1, "conditionTwo", true));
        this.addWorldState(new GoapState(-1, "conditionThree", true));
        // Importance matters now.
        this.addGoalState(new GoapState(1, "condition", true));
        this.addGoalState(new GoapState(10, "conditionTwo", false));
    }
}
```

```java
public class CustomGoapAction extends GoapAction {

	public CustomGoapAction(Object target) {
		super(target);
		this.addEffect(new GoapState(-1, "conditionOne", true));
		this.addEffect(new GoapState(-1, "conditionTwo", false));
		this.addPrecondition(new GoapState(-1, "conditionTwo", true));
	}
}
```

### GoapUnit
A GoapUnit is a Wrapper-Class for all Units managed by a GoapAgent. This class is mainly used for the extended functionality it provides such as immediately changing to a specific GoalState (while keeping the old one queued up) or reseting all stored actions and start planning for the currently most important goal all over again. Since this and the different HashSets needed for storing the states (World- / GoalState) as well as the GoapActions are already present, it is advised to use / extend this class.

#### Default implementation (as advised)
```java
public class CustomGoapUnit extends GoapUnit {

	@Override
	public void goapPlanFound(Queue<GoapAction> actions) {
		// Gets called when a new plan was generated.
	}

	@Override
	public void goapPlanFailed(Queue<GoapAction> actions) {
		// Gets called when the current plan fails and therefore prematurely ends.
		// (i.e. performing an action returns false or an Exception is thrown)
	}

	@Override
	public void goapPlanFinished() {
		// Gets called when a plan finished executing.
	}

	@Override
	public void update() {
		// Gets called each time the update function of the corresponding GoapAgent gets called.
	}
	
	@Override
	public boolean moveTo(Object target) {
		// Is used to provide a way for the Unit to move to a certain target if a GoapAction requires the Unit to be in a certain range to one.
	}
}
```

Adding states and actions to a default implementation can be done by calling the appropriate functions. The elements are as following:
 - WorldState - determines a state of the Units surroundings
 - GoalState - a state the unit tries to achieve
 - AvailableActions - determine the available actions of the Unit

The GoapState for each individual element indicates ([importance], [effect], [value]), where the importance of a goal determines the order in which they are pursued. The importance of a WorldState can be ignored (here represented as -1) since they are only used to describe the current state of the Units surroundings. All of these can be added and removed as desired.

```java
public class CustomGoapUnit extends GoapUnit {

    public CustomGoapUnit() {
        this.addWorldState(new GoapState(-1, "condition", false));
        this.addGoalState(new GoapState(10, "condition", true));
        this.addAvailableAction(new CustomAction(null));
    }
}
```

It is also possible to immediately change the goal of the Unit itself, while keeping the old / previous goal queued up or to reset all actions and start pursuing the currently most important GoalState all over again. Both implementation **must** be used with caution since they interrupt the normal flow of the internal finite state machine (FSM)! This can be done as follows:

```java
// The state is removed after being pursued once. The importance does not matter here.
this.changeGoalImmediatly(new GoapState(1, "condition", true));
```
```java
this.resetActions();
```

#### Custom implementation 
When using a custom implementation is desired, the interface that must be implemented is the IGoapUnit one, since this is required in order to instantitate a GoapAgent object. All functions are called accordingly to the default example presented above. Additionally the functions for retrieving the different GoapStates (World- / GoalStates) as well as the available GoapActions must be specified. These functions get called multiple times. Therefore modifying the states / actions as well as adding / removing ones is possible and allowed. The goals are stored inside a List since they must be ordered according to their importance from time to time.

```java
public class CustomGoapUnit implements IGoapUnit {

	// Functions as define above in the default implementation...

	@Override
	public HashSet<GoapState> getWorldState() {
		// Return all GoapStates representing the current world states.
	}
	
	@Override
	public List<GoapState> getGoalState() {
		// Return all GoapStates representing the current goal states.	
	}

	@Override
	public HashSet<GoapAction> getAvailableActions() {
		// Return all GoapActions that can be taken by the Unit.
	}
}
```

### GoapAction
A GoapAction is a action that can be performed by a GoapUnit in order to reach set goals. These actions are queued after one another, matching the different effects and preconditions of each one. As described in the introduction the different effects influence the order in which the different actions can be taken. The target can be changed as desired / needed. The planner usually chooses the Queue of actions that has the lowest cost (sum of all generateBaseCost() + generateCostRelativeToTarget()). This example covers the "eat cookie action" used in the introduction:

```java
public class Cookie {

	private boolean eaten = false;
	
	public boolean isEaten() {
		return this.eaten;

	public boolean eat() {
		this.eaten = true;
	}
}

public class EatCookieAction extends GoapAction {

	public EatCookieAction(Object target) {
		super(target);
		this.addEffect(new GoapState(-1, "eatingCookie", true));
		this.addEffect(new GoapState(-1, "cookieInHand", false));
		this.addPrecondition(new GoapState(-1, "cookieInHand", true));
	}
	
	// Return true when the action is finished.
	protected boolean isDone(IGoapUnit goapUnit){
		return ((Cookie) this.target).isEaten();
	}
	// Perform the action itself. Return true as long as the action is performed.
	protected boolean performAction(IGoapUnit goapUnit){
		return ((Cookie) this.target).eat();
	}
	// Return the general base cost of the action itself.
	protected float generateBaseCost(IGoapUnit goapUnit){ ... }
	// Return the cost based on the distance to teh target.
	protected float generateCostRelativeToTarget(IGoapUnit goapUnit){ ... }
	// Check if the action can be performed (used for planning and while actual performing)
	protected boolean checkProceduralPrecondition(IGoapUnit goapUnit){ ... }
	// Return true if the action requires the Unit to be in a certain range to the target itself.
	protected boolean requiresInRange(IGoapUnit goapUnit){ ... }
	// Is only called when requiresInRange() returns true. Return true if the Unit is in range of the target.
	protected boolean isInRange(IGoapUnit goapUnit){ ... }
	// General reset function called when isDone() returns true.
	protected void reset(){ ... }

}
```

The order in which the different functions are called is as follows.
While performing a Queue of actions:

1. check isDone()
2. if isDone() returns true, move to next action and do 1. again
3. if requiresInRange() returns true and isInRange() returns false call the moveTo-Function of the GoapUnit and return
3. else checkProceduralPrecondition()
4. if checkProceduralPrecondition() returns true and performAction() false throw error
5. else if checkProceduralPrecondition() returns false return

While generating a new Queue of actions in the planner:

1. checkProceduralPrecondition()