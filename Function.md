**Functions** are reusable sets of effects declared outside of any [[entity]]. Other tags serve as functions in a particular context, such as the Death and [[Effect|Trigger]] tags.

##Declaration

Functions must go in their own file, because they need to be contained in a top level `Functions` tag. Each Function tag has one attribute - `name`.
```
<Functions>
    <Function name="EnemyDeath">
        <Spawn name="DeathPop" />
        <Sound name="EnemyDeath" />
		<Trigger condition="Random &lt; 0.1"><Effect><Spawn name="SmallHealth" /></Effect></Trigger>
		<Trigger condition="Random >= 0.1 And Random &lt; 0.2"><Effect><Spawn name="SmallBolt" /></Effect></Trigger>
		<Trigger condition="Random >= 0.2 And Random &lt; 0.25"><Effect><Spawn name="BigHealth" /></Effect></Trigger>
    </Function>
</Functions>
```

Here is a list of the types of things functions can contain:

###Spawn

This tag is used to create a new entity, with this entity as the parent. It can take two parameters: name and state.

<table>
<tr><th>Attribute</th><th>Required?</th><th>Type</th><th>Description</th></tr>
<tr><th>name</th><th>Yes</th><th>String</th><th>The name of the entity to spawn.</th></tr>
<tr><td>state</td><td>No</td><td>String</td><td>Tells the spawned entity in what state to begin. Defaults to the Start state.</td></tr>
</table>

Specifying the state attribute is useful for single entities with multiple configurations, such as the metal blade flying in different directions.

Additionally, the Spawn tag can contain `X` and `Y` tags within it, which function exactly like the initialization tags for the [[Position Component]]. They will adjust the starting position of the spawned entity.

###Trigger

Please see the page about [[Triggers|Trigger]] for information.

###Component Commands

You can insert any commands that would affect a component here as well, such as [[collision|Collision Component]] and [[movement|Movement Component]]. Just remember they still need to be wrapped with the name of the component, with the exception of [[sound effects|music and sound]], which only require a `Sound` tag to use.

###Func