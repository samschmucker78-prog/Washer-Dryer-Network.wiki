1.	Project Description
a.	Overview: Real time laundry tracking a notification service for Saint Leo University dorm residents. 
b.	Objective: Enable students to check machine availability remotely.
2.	Problem Statement
a.	High demand causes frequent crowding and wait periods trying to use a washer and dryer.
b.	Lack of visibility forces residents to make repeated or long trips to the laundry room to check machine status. 
3.	Architecture/ Platform
a.	Deployment: Containerized service running inside Docker.
b.	Network and Environment: Hosted locally withing the Saint Leo University campus network.
c.	Integration: Users can go the local web page or android app to see washer dryer status. 
4.	Back end support
a.	Background service pulls machine API for status
b.	Data logging service to store machine historical usage and real time state.
c.	SMS/push notifications to user phone
5.	Front end support
a.	Web/ mobile dashboard to show GUI of what machines are in use.
b.	Ability to sign up or remove alerts with one time 2FA
6.	Functionality
a.	Real time machine status to identify is machine is active, closed or open
b.	Custom user notifications
i.	Messages to alert when any machine is open
ii.	Message to alert when machine is open a certain times
7.	Design and user interface
a.	Main dashboard views
i.	Visual grid showing the live status of all units. Devices will be color coded to easily show status. Red = In use, Yellow = Cycle Complete/ Closed, Green = open. 
ii.	Notifications signup at bottom of screen to receive alerts.

