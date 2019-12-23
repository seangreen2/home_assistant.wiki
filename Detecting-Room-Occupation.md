Ever since Google decided to restrict their API and locked everyone out from using the Bluetooth from the Home Minis for Presence Detection, I've had to completely rethink how I want Home Assistant to detect which rooms my wife or I are in.

Without being able to rely on a constant stream of constantly updating data like Bluetooth RSSI, I had to completely rethink my methods of detection and design a kind of "Room Occupation Logic" that could not only detect when a room was occupied, but also maintain that occupation when variables would change such as walking room-to-room and accounting for multiple people in the home.

Please note that this is a constant work in progress and I am continually making tweaks to the system to have it more accurate and representative of our lifestyle. Your home and lifestyle are probably wildly different than mine and you should adjust as appropriate.
***

First, my detection primarily is dependent on motion sensors which also controls our lighting. The automations are heavily designed around the triggering of our motion sensors. If you don't have any, there are ways to trigger presence, but these are probably the best method for the initial detection. The Wyze Motion sensors (INSERT LINK) are the cheapest I have found so far and can integrate with Home Assistant with this Custom Component (INSERT LINK.)

Second, here's my way of thinking when it comes to triggering and then maintaining room occupancy just to give you an idea how and why I set the automations up as I have.

Upon motion trigger, the lights will come on in the room as well as trigger an input boolean for that room. From there, a timer begins in the event motion is no longer detected for X minutes. If no more motion is detected, then the lights and input boolean simply shut off until the next motion event. However, if a device, such as the TV, is currently in use then the timer will repeat itself until it sees that device is no longer in use.

Pretty simple so far. Things get a little more complicated when you add more people and rooms to the mix which makes finding a harmony a bit more challenging.