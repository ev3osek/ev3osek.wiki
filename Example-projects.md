ev3OSEK contains some example projects. Most of them just exist for testing purposes. But the linefollower project actually solves a real problem.

The [getting started guide](Getting started) explains how to build and run projects.

# LineFollower

The linefollower is able to follow a dark thick line on a brighter backround. Actually it doesn't follow the line itself, rather it follows the transition between dark and bright. In this area the light sensor returns a medium ranged value. So the linefollower tries to maintain that predifined value. Deviations will be corrected by driving left or right. The edge of a carpet may be sufficient. Technically it is based on a simple PID controller algorithm.

You'll need the following things
- 2 servo motors
- 1 light sensor
- 1 touch sensor

Connect the sensors and servo motors this way:
- port 2 - light sensor 
- port 3 - touch sensor
- port A - left servo motor
- port B - right servo motor

The light sensor should be mounted facing down about a half centimeter aboveground. We measured huge differences in terms of sensor value range between mounting the sensor 1mm or 20mm aboveground.
Your linefollower should now approximately look like this:

<img src="https://upload.wikimedia.org/wikipedia/commons/7/7a/40365_Line_Follower_Robot.jpg" alt="linefollower" width="400" />

# Other examples

Name | Short description | Definition | Expected behaviour
---| --- | --- | ---
Alarm | 1 tasks, that is started cyclic by 1 alarm. | 1 task with arbitrary priority. Autostart is set to false. 1 alarm that starts the task every 500 ms.  | The tasks is executed every 500ms. Between each executions the task is in idle mode
AlarmTwoTasks | 2 tasks with different priorities and 1 alarm. | 1 task with a lower priority and autostart set to true. 1 task with higher priority and autostart set to false. 1 alarm that starts the task with the high priority every 2 seconds. | The task with the lower priority is executed first and interrupted after 2 seconds, as soon as the task with the higher priority is activated. This repeats every 2 seconds.
AlarmTwoTasksNonPreemptive | 2 tasks with different priorities but non preemptive scheduling. 1 alarm. | 1 tasks with lower priority and autostart set to true. Non preemptive is set to true. 1 task with higher priority and autostart set to false. 1 alarm that executes the tasks with the higher priority every 2 seconds. | The task with the lower priority is started first but it isn't interrupted after 2 seconds.
AlarmTwoTasksResource | 2 tasks with different priority. 1 alarm and 1 ressource. | 1 task with the lower priority access the ressource for 3 seconds, autostart is set to true. 1 task with the higher priority wants to access the ressource too, autostart is set to false. 1 alarm starts the task with the higher priority every 500 ms. | The task with the lower priority will be started first and gets access to the resource. After 500ms the task with the higher priority starts and want to access the resource. The higher one has to wait until the lower task releases the task. Its priority was raised while accessing to the ressource. The higher one will be started once the lower task releases the resource.
OneTask | 1 task. | 1 task with arbitrary priority. | The task is executed continuously.
TwoAlarmTwoTasks | 2 tasks with 2 alarms. | 1 task with low priority, autostart set to false. 1 task with higher priority, autostart set to false. 2 alarms that starts the tasks cyclic - the lower task every 100 ms and the higher every 500ms. | The tasks are started independent. The lower task is started every 100 ms. The higher task is executed every 500 ms, afterwards the lower task.
TwoTasks | 2 tasks with different priorities and 1 event. | 1 task with higher priority waits for the event occuring. The lower task triggers the event. | The task with higher priority will be started first and stops while waiting for the event to occur. The lower task starts and triggers the event. After this only the higher task runs.