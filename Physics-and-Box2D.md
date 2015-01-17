**IMPORTANT** To use physics in your game, you must include `physics` plugin into `non.cfg`.

Physics in Non are small modification of Box2D.

Box2D is a 2D physics library. It is one of the most popular physics libraries for 2D games and has been ported to many languages and many different engines.

For more documentation related to Box2D, please visit [box2d.org](http://box2d.org/). Any Box2D questions not related to Non specifically can best be asked on their forum.

[[assets/physics.gif]]

## Table of Contents ##

  * [Initialization](#initialization)
    * [Gravity](#gravity)
    * [Debug Renderer](#debug-renderer)
    * [Stepping the simulation](#stepping-the-simulation)
  * [Definitions](#definitions)
    * [bodyDef](#bodydef)
    * [fixtureDef](#fixturedef)
    * [jointDef](#jointdef)
  * [Objects/Bodies](#objectsbodies)
    * [Dynamic Bodies](#dynamic-bodies)
    * [Static Bodies](#static-bodies)
    * [Kinematic Bodies](#kinematic-bodies)
  * [Impulses/Forces](#impulsesforces)
  * [Sensors](#sensors)
  * [Contact Listeners](#contact-listeners)

## Initialization ##

### Gravity ###

```javascript
// JavaScript
physics.setGravity(0, -10); 
```

```lua
-- Lua
physics:setGravity(0, -10) 
```

The first thing we need to set up is a 2D vector containing the gravity: `0` to indicate no gravity in the horizontal direction, and -10 is a downwards force like in real life (assuming your y axis points upwards). These values can be anything you like, but remember to stick to a constant scale. In Box2D 1 unit = 1 metre.

### Debug Renderer ###

The next thing we are going to do is setup our debug renderer. You generally will not use this in a released version of your game, but for testing purposes we will set it up now like so:

```javascript
// JavaScript
physics.setDebug(true); 
```

```lua
-- Lua
physics:setDebug(true) 
```

### Stepping the simulation ###

To update our simulation we need to tell our world to step. Stepping basically updates the world objects through time. In a perfect world everyone's frame rate is the same:

```javascript
physics.setStep(1/60f);
```

```lua
physics:setStep(1/60f)
```

### Simulation speed ###

Drinking a lot of Red Bull? Hyperactive? You can adjust simulation speed to fit your needs. Do not use this in release version. In below sample we will speed up our simulation 3 times

```javascript
physics.setSpeed(3);
```

```lua
physics:setSpeed(3)
```

## Definitions ##

Definitions are a collection of various physics-related settings.

### bodyDef ###
| Variable | Default value | Description |
| -------- | ------------- | ----------- |
| `type` | static | Body type. Can be static, dynamic or kinematic. |
| `position` | vector2(0,0) | Body position. |
| `angle` | 0 | The world angle of the body in radians. |
| `linearVelocity` | vector2(0,0) | The linear velocity of the body's origin in world co-ordinates. |
| `angularVelocity` | 0 | The angular velocity of the body. |
| `linearDamping` | 0 | Linear damping is use to reduce the linear velocity. The damping parameter can be larger than 1.0f but the damping effect becomes sensitive to the time step when the damping parameter is large. |
| `angularDamping` | 0 | Angular damping is use to reduce the angular velocity. The damping parameter can be larger than 1.0f but the damping effect becomes sensitive to the time step when the damping parameter is large. |
| `fixedRotation` | false | Should this body be prevented from rotating? Useful for characters. |
| `bullet` | false | Is this a fast moving body that should be prevented from tunneling through other moving bodies? Note that all bodies are prevented from tunneling through kinematic and static bodies. This setting is only considered on dynamic bodies. Warning: You should use this flag sparingly since it increases processing time. |
| `active` | true | Does this body start out active? |
| `gravityScale` | 1 | Scale the gravity applied to this body. |

### fixtureDef ###

| Variable | Default value | Description |
| -------- | ------------- | ----------- |
| `shape` | null | Fixture shape, f.e. math.circle |
| `friction` | 0.2 | The friction coefficient, usually in the range [0,1]. |
| `restitution` | 0 | The restitution (elasticity) usually in the range [0,1]. |
| `density` | 0 | The density, usually in kg/m^2. |
| `isSensor` | false | A sensor shape collects contact information but never generates a collision response. |
| `filter` | no filtering | Contact filtering data. |

### jointDef ###

| Variable | Default value | Description |
| -------- | ------------- | ----------- |
| `type` | unknown | Joint type. Can be: revolute, prismatic, distance, pulley, mouse, gear, wheel, weld, friction, rope or motor. |
| `a` | null | First body to use |
| `b` | null | Second body to use |

Creating and using definitions is simple:

```javascript
// JavaScript
var bodyDef = physics.bodyDef();
bodyDef.type = "dynamic";
bodyDef.position = math.vector(10, 10);
bodyDef.gravityScale = 3;
```

```lua
-- Lua
local bodyDef = physics:bodyDef()
bodyDef.type = "dynamic"
bodyDef.position = math:vector(10, 10)
bodyDef.gravityScale = 3
```

## Objects/Bodies ##

Now if you run your game it will be pretty boring as nothing happens. The world steps but we don’t see anything as we don’t have anything to interact with it. So now we’re going to add some objects.

Bodies come in three different types: dynamic, kinematic and static. Each type is described below.

### Dynamic Bodies ###

Dynamic bodies are objects which move around and are affected by forces and other dynamic, kinematic and static objects. Dynamic bodies are suitable for any object which needs to move and be affected by forces. So now we will create dynamic body from circle shape on position x:20, y:30 and with radius 40:

```javascript
// JavaScript

var bdef = physics.bodyDef();
bdef.type = "dynamic";
bdef.position = math.vector(100, 300);

var body = physics.body(bdef);

var fdef = physics.fixtureDef();
fdef.shape = math.circle(0, 0, 6);
fdef.density = 0.5;
fdef.friction = 0.4;
fdef.restitution = 0.6;

var fixture = physics.fixture(body, def);
```

```lua
-- Lua

local bdef = physics:bodyDef()
bdef.type = "dynamic"
bdef.position = math:vector(100, 300)

local body = physics:body(bdef)

local fdef = physics:fixtureDef()
fdef.shape = math:circle(0, 0, 6)
fdef.density = 0.5
fdef.friction = 0.4
fdef.restitution = 0.6

local fixture = physics:fixture(body, def)
```

Now we have created a ball like object and added it to our world. If you run the game now you should see a ball fall down the screen. This is still fairly boring though, as it has nothing to interact with. So let's create a floor for our ball to bounce on.

### Static Bodies ###

Static bodies are objects which do not move and are not affected by forces. Dynamic bodies are affected by static bodies. Static bodies are perfect for ground, walls, and any object which does not need to move. Static bodies require less computing power.

Let's go ahead and create our floor as a static body. This is much like creating our dynamic body earlier.

```javascript
// JavaScript

var bdef = physics.bodyDef();
bdef.position = math.vector(0, non.height() - 10);

var body = physics.body(bdef);

var fdef = physics.fixtureDef();
fdef.shape = math.rectangle(0, 0, non.width(), 20);

var fixture = physics.fixture(body, fdef);
```

```lua
-- Lua

local bdef = physics:bodyDef()
bdef.position = math:vector(0, non:height() - 10)

local body = physics:body(bdef)

local fdef = physics:fixtureDef()
fdef.shape = math:rectangle(0, 0, non:width(), 20)

local fixture = physics:fixture(body, fdef)
```

Now if you run the game you should see a ball fall and then bounce on our newly created ground. Play around with some of the different values for the ball like density and restitution and see what happens.

### Kinematic Bodies ###

Kinematic bodies are somewhat in between static and dynamic bodies. Like static bodies, they do not react to forces, but like dynamic bodies, they do have the ability to move. Kinematic bodies are great for things where you, the programmer, want to be in full control of a body's motion, such as a moving platform in a platform game.

It is possible to set the position on a kinematic body directly, but it's usually better to set a velocity instead, and letting Box2D take care of position updates.

You can create a kinematic body in much the same way as the dynamic and static bodies above. Once created, you can control the velocity like this: (Move upwards at a rate of 1 meter per second)

```javascript
// JavaScript
kinematicBody.setLinearVelocity(0.0, 1.0);
```

```lua
-- Lua
kinematicBody:setLinearVelocity(0.0, 1.0)
```

## Impulses/Forces ##

Impulses and Forces are used to move a body in addition to gravity and collision. 

Forces occur gradually over time to change the velocity of a body. For example, a rocket lifting off would slowly have forces applied as the rocket slowly begins to accelerate.

Impulses on the other hand make immediate changes to the body's velocity. For example, playing Pac-Man the character always moved at a constant speed and achieved instant velocity upon being moved.

First you will need a Dynamic Body to apply forces/impulses to, see the [Dynamic Bodies](#dynamic_bodies) section above.

### Applying Force ###

Forces are applied in Newtons at a World Point. If the force is not applied to the center of mass, it will generate torque and affect the angular velocity.

```javascript
// JavaScript

// Apply a force of 1 meter per second on the X-axis at pos.x/pos.y of the body slowly moving it right
dynamicBody.applyForce(1.0, 0.0, pos.x, pos.y, true);

// If we always want to apply force at the center of the body, use the following
dynamicBody.applyForceToCenter(1.0, 0.0, true);
```

```lua
-- Lua

-- Apply a force of 1 meter per second on the X-axis at pos.x/pos.y of the body slowly moving it right
dynamicBody:applyForce(1.0, 0.0, pos.x, pos.y, true)

-- If we always want to apply force at the center of the body, use the following
dynamicBody:applyForceToCenter(1.0, 0.0, true)
```

### Applying Impulse ###

Impulses are just like Forces with the exception that they immediately modify the velocity of a body. As with forces, if the impulse is not applied at the center of a body, it will create torque which modifies angular velocity. Impulses are applied in Newton-seconds or kg-m/s.

Immediately set the X-velocity to 1 meter per second causing the body to move right quickly:

```javascript
// JavaScript
dynamicBody.applyLinearImpulse(1.0, 0, pos.x, pos.y, true);
```

```lua
-- Lua
dynamicBody:applyLinearImpulse(1.0, 0, pos.x, pos.y, true)
```

Keep in mind applying forces or impulses will wake the body. Sometimes this behavior is undesired. For example, you may be applying a steady force and want to allow the body to sleep to improve performance. In this case you can set the wake boolean value to false.

```javascript
// JavaScript
dynamicBody.applyLinearImpulse(0.8, 0, pos.x, pos.y, false);
```

```lua
-- Lua
dynamicBody:applyLinearImpulse(0.8, 0, pos.x, pos.y, false)
```

### Player Movement Example ###

In this example, we will make a player run left or right and accelerate to a maximum velocity, just like Sonic the Hedgehog. For this example we have already created a Dynamic Body named 'player'. In addition we have defined a MAX_VELOCITY variable so our player won't accelerate beyond this value. Now it's just a matter of applying a linear impulse when a key is pressed.

```javascript
// JavaScript

var vel = player.body.getLinearVelocity();
var pos = player.body.getPosition();

if (input.keyboard.isDown("A") && vel.x > -MAX_VELOCITY) {			
     player.body.applyLinearImpulse(-0.8, 0, pos.x, pos.y, true);
}

if (input.keyboard.isDown("D") && vel.x < MAX_VELOCITY) {
     player.body.applyLinearImpulse(0.8, 0, pos.x, pos.y, true);
}
```

```lua
-- Lua

local vel = player.body:getLinearVelocity()
local pos = player.body:getPosition()

if input.keyboard:isDown("A") and vel.x > -MAX_VELOCITY) then
     player.body:applyLinearImpulse(-0.8, 0, pos.x, pos.y, true)
end

if input.keyboard:isDown("D") and vel.x < MAX_VELOCITY) then
     player.body:applyLinearImpulse(0.8, 0, pos.x, pos.y, true)
end
```

## Sensors ##

Sensors are Bodies that do not produce automatic responses during a collision (such as applying force). This is useful when one needs to be in complete control of what happens when two shapes collide.
For example, think of a drone that has some kind of circular distance of sight. This body should follow the drone but shouldn't have a physical reaction to it, or any other bodies. It should detect when some target is inside it's shape.

To configure a body to be a sensor, set the 'isSensor' flag to true. An example would be:

```javascript
// JavaScript
fixtureDef.isSensor = true;
```

```lua
-- Lua
fixtureDef.isSensor = true
```

In order to listen to this sensor contact, we need to implement the contact listener events.

## Contact Listeners ##

The Contact Listeners listen for collisions events on a specific fixture. The methods are passed a Contact object, which contain information about the two bodies involved.
The beginContact method is called when the object overlap another. When the objects are no longer colliding, the endContact method is called.

```javascript
// JavaScript

physics.beginContact = function(contact) {
};

physics.endContact = function(contact) {
};
```

```lua
-- Lua

physics.beginContact = function(contact)
end

physics.endContact = function(contact)
end
```