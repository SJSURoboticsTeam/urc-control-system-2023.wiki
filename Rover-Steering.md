A rover is a glorified shopping cart, with each wheel having full 360° steering capability and individually controlled speeds.

This means we have a lot of control over how this rover is able to move through an environment.

## Wheel Configuration
For each leg, we can control two things:

- The angle of the wheel
- The speed of the wheel 

These, grouped together, is a wheel configuration.
Our goal is to correctly set the configuration of each wheel in order to achieve smooth rover movement.

## What is a turn?
When you turn your car, your car follows the path of a circle, with a defined turning radius.

![image](https://github.com/SJSURoboticsTeam/urc-control-system-2023/assets/68492803/5eb7b1b4-9a1a-47a6-ad71-c5206843446f)

Note: As the turn radius increases, the more straight the car will travel.

![image](https://github.com/SJSURoboticsTeam/urc-control-system-2023/assets/68492803/6bc3706c-9d05-4bb2-b8ef-8dad6bd973cc)

In order to differentiate the directions, we define a sign convention, with a negative turning radius being left and a positive one being right.

![image](https://github.com/SJSURoboticsTeam/urc-control-system-2023/assets/68492803/99437aa0-0539-451c-a261-cfb172b583e3)


However in a car, the back wheels are locked. 

## Modes
In order to better visualize how the rover is able to move, we can imagine different "modes" the rover can move in:
- Spin Mode - The rover can spin in place, without moving in a direction linearly.
- Translate Mode - The rover can move in a direction linearly, but doesn't spin
- Drive Mode - The rover acts like a car, moving forward but able to change its heading.
