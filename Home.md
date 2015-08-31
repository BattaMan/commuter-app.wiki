Welcome to the commuter-app wiki!

commuter-app is a Maven Java project that should be easily compiled and run.

When running, use the following command from target (or whichever directory contains the specified .jar):

> java -jar commuter-app-0.0.1-SNAPSHOT-jar-with-dependencies.jar _desired_arrival_time_ _from_address_ _to_address_

where,
* _desired_arrival_time_ is in military time and contains only hours and minutes (i.e. 5:55 PM is 17:55)
* _from_address_ is the address to leave from
* _to_address_ is the address going to

Once started, commuter-app will call the MaqQuest API at regular intervals (currently set at 5 seconds in order to see the functionality behave more quickly) to determine if it is necessary to leave in order to arrive at the to_address at the desired arrival time.  This calculation include 5 minutes of lead time.

Currently, commuter-app sends notifications to sysout at both info and alert levels.  The info level will indicate the number of seconds remaining until it will be time to leave if it's not yet time to leave.  The alert level is only invoked when it's time to leave.  