Briefly, a particle effect consists of some images that are moved around. The images usually use additive blending and some pretty stunning results can be produced with only a few images. Particle effects are good for fire, explosions, smoke, etc. Each particle has many properties that control how it behaves: life, velocity, rotation, scale, etc.

To create particles, you can use [LibGDX particle editor](https://github.com/libgdx/libgdx/wiki/2D-Particle-Editor)

### Properties ###

**Life:** How long a single particle will live.

**Life Offset:** How much life is used up when a particle spawns. The particle is still moved/rotated/etc for the portion of its life that is used up. This allows particles to spawn, eg, halfway through their life.

**X Offset and Y Offset:** The amount in pixels to offset where particles spawn.

**Spawn:** The shape used to spawn particles: point, line, square, or ellipse. Ellipse has additional settings.

**Spawn Width and Spawn Height:** Controls the size of the spawn shape.

**Size:** The size of the particle.

**Velocity:** The speed of the particle.

**Angle:** The direction the particle travels. Not very useful if velocity is not active.

**Rotation:** The rotation of the particle.

**Wind and Gravity:** The x-axis or y-axis force to apply to particles, in pixels per second.

**Tint:** The particle color. Click the little triangle and then use the sliders to change the color. Click in the bar above the triangle to add more triangles. This allows you to make particles change to any number of colors over their lifetime. Click and drag to move a triangle (if it isn’t at the start or end), double click to delete.

**Transparency:** Controls the alpha of the particle.

**Options**
 - **Additive:** For additive blending.
 - **Attached:** Means existing particles will move when the emitter moves.
 - **Continuous:** Means the emitter restarts as soon as its duration expires. Note that this means an effect will never end, so other emitters in the effect that are not continuous will never restart.
 - **Aligned:** The angle of a particle is added to the rotation. This allows you to align the particle image to the direction of travel.
 
 ### Creating and drawing particle ###
 
 To create and draw particle effect, we can use method similar to this
 
```ruby
@particle = NON.particles.effect "fire.particle"

def draw
  NON.particles.draw @particle
end
```