## Intake Stages

The intake has two stages.  The first stage pulls the ball up onto the ramp inside the robot.   The second stage sends the ball out of the holding position for firing or disposal.

### Intake Stage 1

Normal mode is to run the intake motor(s) constantly.

When a ball has entered the first stage and there is a ball in the second stage holding zone, programming needs to turn off the stage 1 intake motors to prevent the ball from pushing against the ball in the holding area.

The arm has no program position control.   It is spring loaded to pull downward against any ball.

### Intake Stage 2

The second stage has multiple states:

1. If there is no ball anywhere in the system, run the intake motors at 20%.
2. The hardwired sensor will assert the brake signal to the intake Talon.  This stops the motor as soon as the ball is in the holding position.
3. If the ball is to be fired, the ramp must be in the closed position, the Talon must be told to override the brake signal, and the Talon is set to 80% power.
4. If the ball is to be disposed, the ramp must be in the open position, the Talon must be told to override the brake signal, and the Talon must be set to XX% power.
5. Once there is no ball in the holding position, the brake override must be cleared or not asserted.

Howto:
* Is there a ball in the holding position?   Get the state of the limit switch from the stage 2 Talon.   If the limit switch is closed there is a ball.  If the limit switch is open there is no ball.  Note that there may be a time lag needed on this as the ball may still be touching the stage 2 wheels.  

#### Firing/Disposal Ramp

The ramp has two states under program control:

1. If there is a ball in the holding position and the color of the ball is the alliance color, then the ramp should be closed (for firing).
2. If there is a ball in the holding position and the color of the ball is _NOT_ the alliance color, then the ramp should be open (for disposal).

Q: Should disposal be automatic or hooked up to the firing button from the OI?

