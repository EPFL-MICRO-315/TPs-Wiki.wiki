⚠ `wiki page used in TP2`

# Introduction to EPuck2 Motors
- The e-puck2 robot is equipped with two stepper motors
- These motors have two windings
- The power in these windings is controlled by 4 signals (a, b, c and d) for each motors
- Look at the [figure 1](#figure-1) showing how these four signals have to be activated to make the motor turn
- Every signal transition is considered as a step
- A rotation of 360° of the wheel corresponds to 1000 steps
  - 20 steps per revolution of the motor combined with a gear reduction of  50:1
- To calculate the distance run by the robot, one must consider the robot wheel's perimeter of 13cm.
- More information on stepper motors:
  - [http://en.wikipedia.org/wiki/Stepper_motor](http://en.wikipedia.org/wiki/Stepper_motor)
  - [http://fr.wikipedia.org/wiki/Moteur_pas_a_pas](http://fr.wikipedia.org/wiki/Moteur_pas_a_pas)
  - in any motor design course, e.g Prof. Perriard's electromechanical conversion course

>### Figure 1
>Activation sequence for the motor 1 control signals
    <p float="left">
      <img src="pictures/epuck2-motors/phases-mot.png" alt="drawing" width="700"/>
    </p>

# Implementation in Code
- The control of the motors can be managed for instance by this [state machine](#figure-2) where the direction (backward and forward) and speed can be handled
>### Figure 2
>State machine with the states of motor control
    <p float="left">
      <img src="pictures/epuck2-motors/states.png" alt="drawing" width="700"/>
    </p>
### 💡 Tips and Tricks
- The 4-bit value in the [state machine figure ](#figure-2) indicates the values you have to put in the 4 binary signals that control the windings of the stepper motor
- To make the motors turn, these signals have to change in a cyclical way according to the FSM (Finite state machine)
- Two timers, one for each motor (timers 6 and timer 7 are recommended) must be used:
  - each timer interrupt makes the motor performing one step
  - the interval of timer interrupt must be set accordingly to the desired speed of each wheel
- There must be a step counter allowing the robot to move for a given number of steps
- Do not consider trapezoidal speed profiles but just rectangular (on-off) speed profiless
- ⚠ On the [state machine figure ](#figure-2) it misses the state **`0000`** where the 2 coils are not supplied at all. This is the state in which the motor must be when it is stopped so as not to consume and especially not to heat; indeed, it should be avoided to remain in the 4 active states for too long