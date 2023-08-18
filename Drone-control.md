The Parrot AR drone 2.0 has a dedicated python library,`pyardrone`, which can be found via this link: https://pyardrone.readthedocs.io/en/latest/intro/. 

The main takeaway of the script below is to demonstrate how the tcp connection works via the `socket` library and thus the drone can receive commands which can be translated into movement. There is also an abort option when ctrl + c is pressed. 

``` ruby import signal
import time
import socket
from pyardrone import ARDrone
drone = ARDrone(host='192.168.1.1', at_port=5556, navdata_port=5554, watchdog_interval=0.5, timeout=0.01, bind=True, connect=True)
drone.navdata_ready.wait()  # wait until NavData is ready

# get local machine name (replace with the server's manually set IP)
host = "192.168.4.20"
port = 9999

def connect():
    # create a socket object
    global server
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    # connection to hostname on the port.
    server.connect((host, port))

#abort upon ctrl+c press
def land():
    drone.land()
    print('landing...')
def signalhandler(sig,frame):
    land()
    raise KeyboardInterrupt
signal.signal(signal.SIGINT, signalhandler)

connect()
drone.takeoff()
print('taking off..')

while True:
    try:
        # receive no more than 1024 bytes
        condition = server.recv(1024)
        condition = condition.decode('ascii')
        print(condition)
        if len(condition) == 0:
            print("Disconnected!")
            connect()

    except (ConnectionResetError, TimeoutError):
        print("host offline, reconnecting..")
        connect()
   
    if int(condition) == 1:
        time.sleep = 1
        drone.move(right = 0.5)
    if int(condition)== 0:
        time.sleep = 1
        drone.move(left = 0.5)
```

The script firstly connects to the drone and to the TCP socket. The host is the ip of your machine that you are using. The port can be set to 9999. When connected, the abort option is initialized and the drone takes off. It then waits for input inside of the while-loop. When an input is received, the drone moves either right or left for 0.5 seconds. 

