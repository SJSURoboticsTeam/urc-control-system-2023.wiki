A rover is a glorified shopping cart, with each wheel having full 360° steering capability and individually controlled speeds.

This means we have a lot of control over how this rover is able to move through an environment.

# Theory 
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

# Usage
## Ackermann Steering
In order to use this ackermann steering library, we need to initialize the ackermann steering object during platform initialization.


First, in `platforms/lpc4078.cpp`, we load all the locations of the wheels in an array of vectors
```c++
// platforms/lpc4078.cpp

static std::array<vector2, 3> wheel_locations = {
    vector2::from_bearing(1, -60 * std::numbers::pi / 180), // Front left
    vector2::from_bearing(1, 60 * std::numbers::pi / 180), // Front Right
    vector2::from_bearing(1, std::numbers::pi), // Back
};
```
We then create an array to store each wheel setting. The ackermann steering library stores the calculated wheel settings into this array.
```c++
// platforms/lpc4078.cpp

static std::array<wheel_setting, 3> wheel_settings;
```
We then create the ackermann steering object
```c++
// platforms/lpc4078.cpp

static ackermann_steering steering(wheel_locations, wheel_settings, 2, 2);
```

Then, in `applications/application.cpp`, each time the control loop will calculate the wheel settings based on the ackermann steering geometry.
```c++
// applications/application.cpp

// Calculate the turning radius
float turning_radius = 1 / std::tan(current_configuration.steering_angle * std::numbers::pi / 180);
// Calculate the current wheel settings.
auto wheel_settings = steering.calculate_wheel_settings(turning_radius, current_configuration.wheel_heading, current_configuration.wheel_speed / 100);
```

## Drive Configuration Updater
In order to keep the drive system from instantly jerking towards the target position every time a new steering command is received, we need to smoothly interpolate between the current steering position and the target steering position.

This is the job of `drive_configuration_updater`

First, the updater is initialized with a few settings:
- Sensitivity affects how quickly the updater will let the values reach the target
  - Higher sensitivities mean the updater will reach the target value faster.
  - Lower sensitivities mean the updater will reach the target value slower.
  - This is essentially the proportional control constant in a PID Controller
- Max Rate defines the largest change the updater is allowed to make
  - If the requested change based on sensitivity is larger than the max rate, then the requested change is clamped to the max rate
  - This acts as a safety in case the values calculated using sensitivity alone produce changes that are way too big
```c++
// applications/application.cpp

drive_configuration_updater configuration_updater;

configuration_updater.set_sensitivity(config_sensitivity);
configuration_updater.set_max_rate(config_max_delta);
```

Then, during the control loop, instead of using the target value directly, the target value is validated, then passed into the updater.
```c++
// applications/application.cpp

// Create a new target and set the updater to go to the new target
drive_configuration target;
target.steering_angle = commands.steering_angle;
target.wheel_heading = commands.wheel_heading;
target.wheel_speed = commands.wheel_speed;

// Validate the target
target = validate_configuration(target);
      
configuration_updater.set_target(target);
```

The updater than makes the calculations based on its settings in order to smoothly interpolate towards the target.
- dt is the time in seconds since the last control loop update.
```c++
// applications/application.cpp

// Update the configuration
configuration_updater.update(dt);
// Get the current configuration
drive_configuration current_configuration = configuration_updater.get_current();
```

# The Implementation
## Ackermann Steering
The meat of the code is located in `urc-control-system-2023/drive/platform_implementations/ackermann_steering.cpp` in the function
```c++
// platform-implementations/ackermann_steering.cpp

std::span<wheel_setting> ackermann_steering::calculate_wheel_settings(float p_signed_turning_radius, hal::degrees p_heading, hal::rpm p_speed)
```

First we figure out where the turning center is:
```c++
// platform-implementations/ackermann_steering.cpp

float turning_radius = std::abs(p_signed_turning_radius);
vector2 turning_circle_center = vector2::from_polar(p_signed_turning_radius, -p_heading * std::numbers::pi / 180);
```

Then we do a few bounds checks:
```c++
// platform-implementations/ackermann_steering.cpp

// Bounds checking:
// float maximum_speed_due_to_angular_speed_constraint = m_maximum_angular_velocity * imaginary_wheel_distance;
// p_speed = std::clamp(p_speed, -maximum_speed_due_to_angular_speed_constraint, maximum_speed_due_to_angular_speed_constraint);
p_speed = std::clamp(p_speed, -m_maximum_wheel_speed, m_maximum_wheel_speed);
```
Note: Only the speed bounds check is used, because the angular speed bounds checks require more knowledge on the dimensions of the rover

Finally we get into the math. For each wheel we must:
- Calculate the direction vector from the turning circle center to the wheel location
- Rotate this vector by 90 degrees (Clockwise or Counterclockwise depending on whether we are turning left or right)
- Calculate the angle of this rotated vector, relative to the rover's forward.

Also if the radius is infinite, we skip this math entirely and just use the wheel headings and speeds. This is so we don't have to deal with infinities in our math.
```c++
// platform-implementations/ackermann_steering.cpp

if(std::isinf(p_signed_turning_radius)) {
    // Translate mode;
    m_wheel_settings[i].angle = p_heading;
    m_wheel_settings[i].wheel_speed = p_speed;
}else {
    vector2 direction = m_wheel_locations[i] - turning_circle_center;
    if(p_signed_turning_radius < 0) {
        m_wheel_settings[i].angle = vector2::bearing_angle(vector2::rotate_90_ccw(direction)) * 180 / std::numbers::pi;
    }else {
        m_wheel_settings[i].angle = vector2::bearing_angle(vector2::rotate_90_cw(direction)) * 180 / std::numbers::pi;
    }
    float wheel_distance = vector2::length(direction);
    m_wheel_settings[i].wheel_speed = p_speed * wheel_distance / imaginary_wheel_distance;
}
```

## Drive Configuration Updater
For each value: `steering_angle`, `wheel_heading`, and `wheel_speed`, the difference between the current value and target value is calculated. This error is then multiplied by that value's sensitivity. The result is then clamped down to the maximum rates, then the current value is updated based on this calculated rate.
```c++
// implementations/drive_configuration_updater.cpp

m_delta.steering_angle_rate = (m_target.steering_angle - m_current.steering_angle) * m_sensitivity.steering_angle;
m_delta.wheel_heading_rate = (m_target.wheel_heading - m_current.wheel_heading) * m_sensitivity.wheel_heading;
m_delta.wheel_speed_rate = (m_target.wheel_speed - m_current.wheel_speed) * m_sensitivity.wheel_speed;

m_delta.steering_angle_rate = std::clamp(m_delta.steering_angle_rate, -m_max_rate.steering_angle_rate, m_max_rate.steering_angle_rate);
m_delta.wheel_heading_rate = std::clamp(m_delta.wheel_heading_rate, -m_max_rate.wheel_heading_rate, m_max_rate.wheel_heading_rate);
m_delta.wheel_speed_rate = std::clamp(m_delta.wheel_speed_rate, -m_max_rate.wheel_speed_rate, m_max_rate.wheel_speed_rate);

m_current.steering_angle += m_delta.steering_angle_rate * dt;
m_current.wheel_heading += m_delta.wheel_heading_rate * dt;
m_current.wheel_speed += m_delta.wheel_speed_rate * dt;