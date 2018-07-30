# Installation

## MySQL database
It is used to store temperature values (and time, and location) on a remote server, so you have to take care of that first. _If you decide to install the "remote" server on the Raspberry itself, it's your choice._
All I need from you is to **create a MySQL database called "temperature"**, open a firewall so that Raspberry can access it, and give full rights to some database user so that Raspberry can create a necessary table there. Ideally the user is called "pi" with a password "lame", otherwise you'll have to specify the values on the command line of the python program. And **remember the IP address of the server**.

## Python modules

### MySQL client library

Python will need this to access the DB:

`sudo apt-get install python-mysqldb`

### Inter-integrated Circuit (i2c) communication
Raspberry has no analog inputs so we need the Analog-Digital Converter (ADC) to read the temperature sensor.
To communicate with another integrated circuit (the ADC) we need to enable a special i2c device on the Raspberry. Therefore, **edit the /boot/config.txt** file and make sure you have this line un-commented:

`dtparam=i2c_arm=on`

**Reboot** your berry and you should see the new /dev/i2c-1 device.
Python needs a library to use it - [SMBus](https://pypi.org/project/smbus2/), so install it:

`pip install smbus2`

### Object-Relational mapping
Now this was not necessary but instead of writing the SQLs we just used a simple ORM library called peewee:

`pip install peewee`

That's it, now you are good to go.

# Running the monitor program
If you want to run it with all the default values, then simply enter the MySQL server IP address, e.g.:

`python temperature_alarm.py -h 192.168.0.123`

(assuming your DB is running on 192.168.0.123).
And you should see something like this:

> 2018-07-30 23:16:18,975 [INFO] (TempSensor) Measured temp: 24.00<br>
> 2018-07-30 23:17:19,206 [INFO] (TempSensor) Measured temp: 24.00<br>
> 2018-07-30 23:18:05,133 [INFO] (Controller) When: 2018-07-30 23:17:19.210000; Where: Secret rooms, Temp: 24.0<br>

Terminate it by pressing Ctrl-C (you may have to wait for all the threads to finish).

There are lots of options, you get their description if you simply run the program without any parameters:

`python temperature_alarm.py`

>Usage: temperature_alarm.py -h host [-m mode] [-s] [-c] [-d dbname] [-u username] ...<br>
> Reads temperature and rings an alarm if it gets too hot (or if we fail to connect to the DB on the host).<br>
> -m=mode: where mode is one of the three: SENSOR, CONTROLLER, or BOTH<br>
>          Sensor mode only reads the temperature sensor and sends the data to a MySQL DB.<br>
>          Controller reads the values from the DB and makes noises if it's too hot.<br>
>          Both is both at the same time (DEFAULT = both).<br>
> -d dbname: DEFAULT = temperature<br>
> -u username: DEFAULT = pi<br>
> -p password: DEFAULT = lame<br>
> -L location_name: description of the sensor location (DEFAULT = Raspberry Fields)<br>
> -a seconds: how aften does the sensor measure the temperature (DEFAULT = 60), Min 10 secs.<br>
> -b seconds: how often does the controller query the DB to check the temperature (DEFAULT = 120), Min 30 secs.<br>
> -t celsius: max temperature. The controller raises an alarm above this value (DEFAULT = 35.5)<br>
> -n seconds: noise duration during the alarm (DEFAULT = 10), between 1 and 60.<br>
> -r seconds: rest period, delay between the STARTING moments of consecutive noises during an alarm (DEFAULT = 600)<br>
> -c: lower screen log level to DEBUG (DEFAULT level is INFO)<br>
> -s: lower syslog level to INFO (DEFAULT level is WARNING)<br>
> AN EXAMPLE:<br>
> temperature_alarm.py -h 192.168.0.11 -c -u monika -n 20 -r 20<br>
>   This would work both as a sensor and a controller, print lots of debugging info to the screen,<br>
>   connect to the 'temperature' database using user name 'monika' and would beep the buzzer almost continuously<br>
>   if an alarm is raised because the delay interval between the starts of the beeps equals to the duration of the beep.<br>
