The traffic light system needs this basics:
* *Switch* - Defines how a traffic light is switching between red and green
* *Traffic Light* - Defines a traffic light and create all needed references to all lights
* *Traffic Light Controller* - Defines the phases of a cross

# Traffic Light Switch
Here you define how the traffic light comes from red to green or from green to red. Additional you can setup that the traffic light supports green blinking. Each step is executed in given order, each item is running in parallel. So you can switch between one or more lights to the same time.

# Traffic Light
Here you define each light (red, yellow, green) references to the mesh renderer (for emission textures) and lights. The switch between lights is smooth, see switch curve and speed.

# Traffic Light Controller
Here you define the phases of a cross. The steps are executed in defined order and continues after given waiting time. For each step you can define one or more traffic lights they should switch to given color. On the end the cycle restarts.