Ever since Google decided to restrict their API and locked everyone out from using the Bluetooth form the Home Minis for Presence Detection, I've had to completely rethink how I want Home Assistant to detect which rooms my wife or I are in.

Without being able to rely on a constant stream of constantly updating data like Bluetooth RSSI, I had to completely rethink my methods of detection and design a kind of "Room Occupation Logic" that could not only detect when a room was occupied, but also maintain that occupation when variables would change such as walking room-to-room and accounting for multiple people in the home.

