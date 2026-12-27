# raspPiTempMonitor


What is this?
It's just a simple temperature monitor for raspberry pi that runs on port 5000 using flask to expand my knowledge of the linux operating systems, commands and debugging it using only a terminal instead of the easily accessible GUI and tools that im given. 

Why? What's the point?
As stated above, it was for learning further linux commands and troubleshooting on if something went wrong, alongside how to host websites and stuff locally using nginx, flask and integrating it with matlab and csv files.

Technologies used:
1 Raspberry pi 3B 
1 Digital Red LED [For simplicity sakes, the breadboard stuff was starting to annoy me.. sorry!]
3 Jumper wires [female-male]
Python
nginx
Flask
Pi OS

Lessons learned?
The most probable one was integrating three key aspects of computers - 
Hardware, software and networks 
Hardware - At first, it was a simple series circut with a resistor, a few jumper wires and a barebone LED in which I switched out for a digital LED.
I also realised that, despite being easier, all you actually needed to do was just list that it was a digital LED by setting active_high = False

Software- Probably the biggest out of the three, 
I learned how to integrate javascript, HTML, CSS, CSV, Flask, Python, MatpilotLB and so much more. 
Additionally I achieved on what I wanted to learn - Linux commands that were unfamilar, 
Namely, I didn't understand on how to set a background task that starts on boot and set it to active 24/7, this was achieved for both the website handler and the actual temperature monitoring scripts
Also, I learned how to make scripts in the terminal itself using nano, and all I can say is that was probably the ugliest indentation I have ever seen, so much so that I manually pressed out the spaces.

I learned how to rename files, delete files, create files
Where the root and core of the raspberry pi lie in and how to access them using elevated permission [sudo] 



Networking - I learned a fair bit here too,
I used a SSH connection through windows powershell [Boo] to do everything because it was much faster than using pi connnect in my head [not really, like a few good seconds faster]
I also learned how to setup a SFTP server and how to manage my raspberry pi remotely, this raspberry pi is gonna be used as a SFTP server yes, is it necessary? No is it enjoyable to do? Yes

The rest was stuff I already knew unfortunately so I couldn't really learn tons.


So, the key lesson from here is understanding how software,hardware and networks interact with eachother and simple stuff you can amke from them that cna make quite a difference.
Building everything is the easy part, configuring and maintaining it is where it actually gets tricky.
If you don't know much about networks, you might struggle at times.
For example, you might never know what port 5000 is used for and that it is what flask uses to host your website and you will be smacking your head against the wall trying to figure out why your website isnt loading on your ip address.

Ultamitely, this was a fun little project to do, I dont have the most amount of time and hence why SecSwitch grew to a halt for the maybe one person actually curious about this. 
