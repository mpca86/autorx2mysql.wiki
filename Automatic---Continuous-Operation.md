Option #1 - Operation as a systemd Service (RECOMMENDED)
autorx2mysql can be operated in a 'continuous' mode, running as a systemd service.

To set this up, the UDP_to_MySQL_logger.service file (located in /) must be edited to include your username, and the path to this directory.

`$ sudo cp UDP_to_MySQL_logger.service /etc/systemd/system/`
`$ sudo nano /etc/systemd/system/UDP_to_MySQL_logger.service`

If you are not running auto_rx as the 'pi' user, you will need to edit the auto_rx.service file and modify the ExecStart, WorkingDirectory and User fields. Otherwise, leave all settings at their defaults:

`[Unit]`
`Description=UDP_to_MySQL_logger`
`After=syslog.target`

`[Service]`
`ExecStart=/usr/bin/python /home/pi/radiosonde_auto_rx/auto_rx/UDP_to_MySQL_logger.py`
`Restart=always`
`RestartSec=120`
`WorkingDirectory=/home/pi/radiosonde_auto_rx/auto_rx/`
`User=pi`
`SyslogIdentifier=UDP_to_MySQL_logger`

`[Install]`
`WantedBy=multi-user.target`

Once/if edited, install and start the service using:

`$ sudo systemctl enable UDP_to_MySQL_logger.service`
`$ sudo systemctl start UDP_to_MySQL_logger.service`

The log output can be viewed by running:

`$ sudo journalctl -u UDP_to_MySQL_logger.service -f -n`

To stop the service, simply run:

`$ sudo systemctl stop UDP_to_MySQL_logger.service`