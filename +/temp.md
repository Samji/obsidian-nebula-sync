music -> first aid room cab3 -> server room
server room - cleaning store 1-3 - room 18
we couldnt get wifi connected to the music wifi - why?
1300 is being sent from the first aid room and its 
Nathans diagnostics are all in his head

cable from server room to first aid room has supposedly been split when county originally installed it
We have a cable at the music switch that goes straight from the server room - testing with that
untagged 1300 is across the switch but apparently vlan 1 is still needed on the new switch
Nathan admitted he configured the switch wrong at the start and now hes plugging and unplugging cables
he cant ping the main switch from the music switch - doesnt say much at all just thinking
in he goes straioght to ive unplugged a cable from the main switch
trying to just say the obvioius - are you sure you plugged in the right temporary cable - WHA?! its connected bro
Naths going to a doctors appointment 11:26 - now what you can do, can i trust you with it
such confidence
room 18 switch - doesnt fit, great planning - its too long

taking out cleaning store 1 switch
wifi is turning on and off becuase spannig tree is enabled apparently
port 6 & 8 - phone
port 5 - printer
port 9 & 24 - appletvs
port  20 - phone and printer

cleaning store uplink - 192.168.0.32
port 1 - Library AP
|   |   |   |
|port|tagged|untagged|
|1|2,20,50,250,1301,1302,1303,1305,1306,1308,1309,1310,1315,1316,1317|1300|
port 10 - rm10 AP
|10|2,20,50,250,1301,1302,1303,1305,1306,1308,1309,1310,1315,1316,1317|1300|
port 13 - quiet room AP
|13|2,20,50,250,1301,1302,1303,1305,1306,1308,1309,1310,1315,1316,1317|1300|

voip - blue
printers - yellow
aps - green
up links - red
cctv - purple

aps - voip - appletvs - printers