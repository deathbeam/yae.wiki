## Physics module ##
To load physics module, we need to add this to top of main script:

```ruby
require 'non/physics'
```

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
    * [Body definitions](#body-definitions)
    * [Fixture definitions](#fixture-definitions)
  * [Objects/Bodies](#objectsbodies)
    * [Dynamic Bodies](#dynamic-bodies)
    * [Static Bodies](#static-bodies)
    * [Kinematic Bodies](#kinematic-bodies)
  * [Impulses/Forces](#impulsesforces)
  * [Sensors](#sensors)
  * [Contact Listeners](#contact-listeners)

## Initialization ##

### Gravity ###

```ruby
Physics.set_gravity(0, -10)
```

The first thing we need to set up is a 2D vector containing the gravity: `0` to indicate no gravity in the horizontal direction, and -10 is a downwards force like in real life (assuming your y axis points upwards). These values can be anything you like, but remember to stick to a constant scale. In Box2D 1 unit = 1 metre.

### Debug Renderer ###

The next thing we are going to do is setup our debug renderer. You generally will not use this in a released version of your game, but for testing purposes we will set it up now like so:

```ruby
def render(dt)
    Physics.draw
end
```

### Stepping the simulation ###

To update our simulation we need to tell our world to step. Stepping basically updates the world objects through time. In a perfect world everyone's frame rate is the same:

```ruby
Physics.set_step(1/60.0)
```

### Simulation speed ###

Drinking a lot of Red Bull? Hyperactive? You can adjust simulation speed to fit your needs. Do not use this in release version. In below sample we will speed up our simulation 3 times

```ruby
Physics.set_speed(3)
```

## Definitions ##

Definitions are a collection of various physics-related settings.

### Body definitions ###
| Variable | Default value | Description |
| -------- | ------------- | ----------- |
| `type` | static | Body type. Can be static, dynamic or kinematic. |
| `position` | [0,0] | Body position. |
| `angle` | 0 | The world angle of the body in radians. |
| `linear_velocity` | [0,0] | The linear velocity of the body's origin in world co-ordinates. |
| `angular_velocity` | 0 | The angular velocity of the body. |
| `linear_damping` | 0 | Linear damping is use to reduce the linear velocity. The damping parameter can be larger than 1.0f but the damping effect becomes sensitive to the time step when the damping parameter is large. |
| `angular_amping` | 0 | Angular damping is use to reduce the angular velocity. The damping parameter can be larger than 1.0f but the damping effect becomes sensitive to the time step when the damping parameter is large. |
| `fixed_rotation` | false | Should this body be prevented from rotating? Useful for characters. |
| `bullet` | false | Is this a fast moving body that should be prevented from tunneling through other moving bodies? Note that all bodies are prevented from tunneling through kinematic and static bodies. This setting is only considered on dynamic bodies. Warning: You should use this flag sparingly since it increases processing time. |
| `active` | true | Does this body start out active? |
| `gravity_scale` | 1 | Scale the gravity applied to this body. |

### Fixture definitions ###

| Variable | Default value | Description |
| -------- | ------------- | ----------- |
| `shape` | null | Fixture shape, f.e. math.circle |
| `friction` | 0.2 | The friction coefficient, usually in the range [0,1]. |
| `restitution` | 0 | The restitution (elasticity) usually in the range [0,1]. |
| `density` | 0 | The density, usually in kg/m^2. |
| `sensor` | false | A sensor shape collects contact information but never generates a collision response. |

Creating and using definitions is simple:

```ruby
body = Physics.body(type: 'dynamic', position: [10, 10], gravity_scale: 3)
```

## Objects/Bodies ##

Now if you run your game it will be pretty boring as nothing happens. The world steps but we don’t see anything as we don’t have anything to interact with it. So now we’re going to add some objects.

Bodies come in three different types: dynamic, kinematic and static. Each type is described below.

### Dynamic Bodies ###

Dynamic bodies are objects which move around and are affected by forces and other dynamic, kinematic and static objects. Dynamic bodies are suitable for any object which needs to move and be affected by forces. So now we will create dynamic body from circle shape on position x:20, y:30 and with radius 40:

```ruby
body = Physics.body({
    type: 'dynamic', 
    position: [100, 300]
})

fixture = Physics.fixture(body, {
    shape: Shapes.circle(0, 0, 6),
    density: 0.5,
    friction: 0.4,
    restitution: 0.6
})
```

Now we have created a ball like object and added it to our world. If you run the game now you should see a ball fall down the screen. This is still fairly boring though, as it has nothing to interact with. So let's create a floor for our ball to bounce on.

### Static Bodies ###

Static bodies are objects which do not move and are not affected by forces. Dynamic bodies are affected by static bodies. Static bodies are perfect for ground, walls, and any object which does not need to move. Static bodies require less computing power.

Let's go ahead and create our floor as a static body. This is much like creating our dynamic body earlier.

```ruby
body = Physics.body(position: [0, App.height - 10])

fixture = physics.fixture(body, shape: Shapes.rectangle(0, 0, App.width, 20))
```

Now if you run the game you should see a ball fall and then bounce on our newly created ground. Play around with some of the different values for the ball like density and restitution and see what happens.

### Kinematic Bodies ###

Kinematic bodies are somewhat in between static and dynamic bodies. Like static bodies, they do not react to forces, but like dynamic bodies, they do have the ability to move. Kinematic bodies are great for things where you, the programmer, want to be in full control of a body's motion, such as a moving platform in a platform game.

It is possible to set the position on a kinematic body directly, but it's usually better to set a velocity instead, and letting Box2D take care of position updates.

You can create a kinematic body in much the same way as the dynamic and static bodies above. Once created, you can control the velocity like this: (Move upwards at a rate of 1 meter per second)

```ruby
kinematic_body.set_linear_velocity(0.0, 1.0)
```

## Impulses/Forces ##

Impulses and Forces are used to move a body in addition to gravity and collision. 

Forces occur gradually over time to change the velocity of a body. For example, a rocket lifting off would slowly have forces applied as the rocket slowly begins to accelerate.

Impulses on the other hand make immediate changes to the body's velocity. For example, playing Pac-Man the character always moved at a constant speed and achieved instant velocity upon being moved.

First you will need a Dynamic Body to apply forces/impulses to, see the [Dynamic Bodies](#dynamic_bodies) section above.

### Applying Force ###

Forces are applied in Newtons at a World Point. If the force is not applied to the center of mass, it will generate torque and affect the angular velocity.

```ruby
# Apply a force of 1 meter per second on the X-axis at pos.x/pos.y of the body slowly moving it right
dynamic_body.apply_force(1.0, 0.0, pos.x, pos.y, true)

# If we always want to apply force at the center of the body, use the following
dynamic_body.apply_force_to_center(1.0, 0.0, true)
```

### Applying Impulse ###

Impulses are just like Forces with the exception that they immediately modify the velocity of a body. As with forces, if the impulse is not applied at the center of a body, it will create torque which modifies angular velocity. Impulses are applied in Newton-seconds or kg-m/s.

Immediately set the X-velocity to 1 meter per second causing the body to move right quickly:

```ruby
dynamic_body.apply_linear_impulse(1.0, 0, pos.x, pos.y, true)
```

Keep in mind applying forces or impulses will wake the body. Sometimes this behavior is undesired. For example, you may be applying a steady force and want to allow the body to sleep to improve performance. In this case you can set the wake boolean value to false.

```ruby
dynamic_body.apply_linear_impulse(0.8, 0, pos.x, pos.y, false)
```

### Player Movement Example ###

In this example, we will make a player run left or right and accelerate to a maximum velocity, just like Sonic the Hedgehog. For this example we have already created a Dynamic Body named 'player'. In addition we have defined a MAX_VELOCITY variable so our player won't accelerate beyond this value. Now it's just a matter of applying a linear impulse when a key is pressed.

```ruby
vel = player.body.get_linear_velocity
pos = player.body.get_position

if Keyboard.down('A') and vel.x > -MAX_VELOCITY	
    player.body.apply_linear_impulse(-0.8, 0, pos.x, pos.y, true)
end

if keyboard.down('D') and vel.x < MAX_VELOCITY)
    player.body.apply_linear_impulse(0.8, 0, pos.x, pos.y, true)
end
```

## Sensors ##

Sensors are Bodies that do not produce automatic responses during a collision (such as applying force). This is useful when one needs to be in complete control of what happens when two shapes collide.
For example, think of a drone that has some kind of circular distance of sight. This body should follow the drone but shouldn't have a physical reaction to it, or any other bodies. It should detect when some target is inside it's shape.

To configure a body to be a sensor, set the 'sensor' flag to true. An example would be:

```ruby
fixture_def[:sensor] = true
```

In order to listen to this sensor contact, we need to implement the contact listener events.

## Contact Listeners ##

The Contact Listeners listen for collisions events on a specific fixture. The methods are passed a Contact object, which contain information about the two bodies involved.
The begincontact method is called when the object overlap another. When the objects are no longer colliding, the endcontact method is called.

```ruby
def begincontact(contact)

end

def endcontact(contact)

end
```