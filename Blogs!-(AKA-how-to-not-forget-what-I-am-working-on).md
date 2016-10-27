# 10/26/2016
## Started Adding Data Types for Commands, Command Groups, Solenoids, and Double Solenoids
This is a big process.  Commands are complex types and are treated specially in the robot side application.  The view model work being done on this is trivial right now.  It does not have any of the features required for executing the command and not all of the properties are implemented, however I need to stop for the night.  Note this is an update for a few days that were not accounted for and I forget exactly the problems I faced there.

# 10/18/2016
## Changed CANTalon to only have 1 PID Configuration
This change is to avoid complications down the road.  If this is implemented, the `CANTalonIOService` would not be responsible for multiple configurations, but rather the `CANTalonProvider` would be.  Also fixed a bug that would cause the VS plugin to hang when opening a file.  This was due to incorrect use of the `async` keyword when it should not have been used.  This resulted in a call which was meant to be asynchronous actually being synchronous instead.

# 10/17/2016
## Began work on RobotSideApp
This started by creating a blank "SampleRobot" project using the WPILib visual studio plugin.  Added a basic `RobotViewModelBase`-derived class which does not automatically start the `IHierarchialAccessRoot` loop.  I also started making the `IOService` for the real robot and encountered some snags along the way.  This is only because I based the `IRobotIOService` on the view-model instead of looking back to the WPILib documentation.  Some values don't have `get` access and some values only have `set` access in a function which takes two values as an argument.  This abstraction is dealt with by the view-model.

The tricky thing I came across with the `CANTalonIOService` was how the PID configs are setup.  on the `WPILib.CANTalon` class, there is an enabled PID profile, then the P,I,D,etc. values in the class itself, therefore, the only way to access the other P,I,D,etc. values of the other config is to swap them.  This is not desirable and thus I will be removing the ability to swap between PID configs until a later date.  However, this has not been started yet.

# 10/11/2016
## Lots of Various Fixes
See the Commit log/issue log for more details, but mainly:
* `PIDControllerSRXViewModel` now correctly updates the IO Service
* Expression Evaluator is now `async` capable
* Various `PropertyChanged` Bug fixes
* Various WebFramework fixes

# 10/10/2016
## Integrated new WebHooks system into Visual Studio designer
This works for the most part now!  The updates from the server application in `SocketTestApp` correctly propagate to the Visual Studio designer.  Right now a refresh of the `DataGridView`updates this correctly.  There was not much standing in the way of this to happen, but fixing the bugs along the way and dealing with issues that came up took a little while.

# 10/9/2016
## Fixed the Infinite Loop Propagation Issue (but also brought up another problem)
As outlined in #57, there is an issue where high latency or high throughput connections will result in a loop of requests going from the client to the server and back again causing old values to potentially pop back up and overwrite new ones.  This is caused by the fact that the Event Propagation system was called in the `SetProperty` Method of `ViewModelBase`; this is a very low-level area of the class, therefore the high level network system could not see whether these propagations were caused by a network request, or a change coming somewhere else in the client.  By moving this propagation to the `RobotViewModelBase`, the `IHierarchialAccessRoot` methods can determine whether to propagate or not, therefore the `RequestDelegator` and the rest of the WebFramework.

This fix does not come without its problems, however.  Since `PropertyChanged` events do not bubble up to the base, only modifications through `IHierarchialAccessRoot` will propagate to the network.  While this is the only method used in the Visual Studio plugin and thus is not a problem there, it is an issue because the entire interface of `IHierarchialAccess` and the actual properties of all of the viewmodels reflect a relationship that their Properties can be modified directly, however are in no cases actually modified directly, therefore, the question as to why these properties are hard-coded instead of dynamically loaded can be raised.  A simple answer to this is that the work has already been done and building an infrastructure to support the new dynamic system would take a lot of time, but it appears to be somewhat of a design oversight after the fact.  This will not be reported as an issue for this reason.

# 10/8/2016 10:45 PM
## Lots of Work on Socket Communications
Today I worked on documenting the entire WebFramework library along with fixing any bugs along the way.  Another significant thing that was accomplished was really working out how the propagation of updates across the web is going to work, however, the issue with redundant calls and the infinite loop in high-latency scenarios is still an issue.  The idea with the updates is there are two servers: one receives connection requests from clients which plan on sending requests to the server; the second receives connection requests from clients which plan on receiving propagated updates from the server.  This goes against the idea of a client a little bit, however the new idea of a client is an entity which requests a connection, while the server listens for these requests and branches them off.  The latter client only initializes the connection; it does not send anything.  It just opens up that socket for updates using `SocketListenerFactory`
