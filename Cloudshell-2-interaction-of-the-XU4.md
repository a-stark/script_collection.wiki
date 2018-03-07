# The cloudshell2 fan

source code:
https://code.launchpad.net/~kyle1117/+junk/cloudshell2-fan

another fan control

https://github.com/crazyquark/xu4-cloudshell2-fancontrol/blob/master/cloudshell-lcd


# The LCD panel

configure HDMI and LCD panel to have display at the same time.
https://forum.odroid.com/viewtopic.php?f=93&t=15666

Github old source
https://github.com/mdrjr/cloudshell_lcd

operating LCD under cloudshell
https://forum.odroid.com/viewtopic.php?f=146&t=26311&start=50

switch between LCD and monitor screen
https://forum.odroid.com/viewtopic.php?f=95&t=26841#p188974

software steps for working LCD:
https://forum.odroid.com/viewtopic.php?f=147&t=27605&p=195896#p195895


# Utilizing the GPIO connector

A good explanation about the basics of the 12pin port can be found [in the manufacturer wiki](https://wiki.odroid.com/odroid-xu4/application_note/gpio/enhancement_12pins). You certainly have to look in the [Pin description](https://wiki.odroid.com/odroid-xu4/hardware/expansion_connectors#con_11_-_2x6_pins) to understand, which pins can be used, and how.

Therefore, we need to export at first the correct GPIO port 


# The Inter IC (I2C) protocol

There is a nice [introduction video](https://www.youtube.com/watch?v=6IAkYpmA1DQ), which explains the basics of the **I**nter **I**ntegrated **C**ircuit communication (I2C) protocols. 

The [12pin connector](https://wiki.odroid.com/odroid-xu4/hardware/expansion_connectors#con_11_-_2x6_pins) of the odroid xu4 has for instance two pins, which adhere the I2C communication protocol. For this, only two wires are required, one is called the `Serial Clock` (SCL) and the other `Serial Data` (SDA).

## How does the protocol work?

The protocol consists of a number of 8bit words and a handshake signal (ack => acknowledgement, this is a check after each received byte).

All devices are signal each other by pulling **down** SDA and/or SCL line. Therefore pull-**up** resistors are required to ensure the communication make the two transmission lines _high-impedance lines_, meaning that the idle condition for each state is _high_. Both transmission lines are in an [open drain design](https://en.wikipedia.org/wiki/Open_collector). So the pull-up resistors are essentially used to control transitions from high and low states and provide flow control and [arbitration mechanisms](https://en.wikipedia.org/wiki/Arbiter_(electronics)).

Typically 10k is used for 100kbps and 4k for 400kbps transmission speed.

Each device connected to the I2C bus (so basically to the two connections SCL and SDA) can be a _transmitter_ or a _receiver_ and can switch roles during a bus transaction.

The master device generates the clock and initiates the communication with the slave device(s).
