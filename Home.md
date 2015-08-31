Welcome to the commuter-app wiki!

commuter-app is a Maven Java project that can alert you when you need to leave in order to arrive at a destination based on current travel times between a from and to address.  Currently, it uses a very simple calculation, but could be enhanced to collect and analyze historical data in order to predict whether the current commute time is reflective of the full commute (i.e. if the current commute is 20 minutes, should we allow for 30 minutes because the commute gets worse over the next 20 minutes).

When running, use the following command from target (or whichever directory contains the specified .jar):

> java -jar commuter-app-0.0.1-SNAPSHOT-jar-with-dependencies.jar _desired_arrival_time_ _from_address_ _to_address_

where,
* _desired_arrival_time_ is in military time and contains only hours and minutes (i.e. 5:55 PM is 17:55)
* _from_address_ is the address to leave from
* _to_address_ is the address going to

Once started, commuter-app will call the MaqQuest Directions API at regular intervals (currently set at 5 seconds in order to see the functionality behave more quickly) to determine if it is necessary to leave in order to arrive at the to_address at the desired arrival time.  This calculation includes 5 minutes of lead time.

Currently, commuter-app sends notifications to sysout at both info and alert levels.  The info level will indicate the number of seconds remaining until it will be time to leave only when it's not yet time to leave.  The alert level is only invoked when it's time to leave.  Additional notification listeners can easily be added and info level messages can be ignored.

There is a long list of things yet to do, since the project is currently used as a POC.  Some of these things include:

* Implement a logging framework
* Add more unit tests
* Make the input more user friendly
* Implement additional notification listeners such as file, email, SMS, etc.
* Input data validation
* Accept lead time as a parameter
* Package in a more user friendly manner
* Collect and analyze historical data in order to better predict arrival time
* UI
* Allow listeners to subscribe to only info or alert messages
* ...and many more

