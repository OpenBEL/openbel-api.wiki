This short guide will walk through setting up OpenBEL API w/ [Puma][Puma] to run through [Systemd][Systemd]. You may want to do this in a server deployment to:

1. Start OpenBEL API on system boot.
2. Control start, stop, and restart of OpenBEL API using Systemd.

-----

## Puma configuration

The first thing we need is a Puma configuration. Here is an example.

Notice the `rackup` configuration property that is pointing to the location of OpenBEL API's `config.ru` (i.e. Rack app) file to launch.

*puma_config.rb*
```ruby
#!/usr/bin/env puma

raise "GEM_HOME must be set" unless ENV['GEM_HOME']

# Directory that puma operates out of.
directory       '/var/lib/puma'

# The PID file location.
pidfile         '/var/run/puma.pid'

# State and configuration parameters of Puma process.
state_path      '/var/run/puma.state'

# Redirect STDOUT to STDERR.
stdout_redirect '/var/log/puma/puma.log', '/var/log/puma/puma.log', true

# Do not daemonize the Puma process on JRuby. Faulty.
# Instead background the puma start process.
daemonize       false

# Bind TCP to all network interfaces and port 9000.
bind            'tcp://0.0.0.0:9000'

# Puma threads, minimum of 1, maximum of 8
threads         1, 8

# Production environment configuration (for OpenBEL API application).
environment     'production'

# The OpenBEL API rack app to start.
rackup          "#{ENV['GEM_HOME']}/gems/openbel-api-0.4.0-java/app/openbel/api/config.ru"

# Bind the server to “url”. “tcp://”, “unix://” and “ssl://” are the only
# accepted protocols.
#
# The default is “tcp://0.0.0.0:9292”.
#
# bind 'tcp://0.0.0.0:9292'
# bind 'unix:///var/run/puma.sock'
# bind 'unix:///var/run/puma.sock?umask=0111'
# bind 'ssl://127.0.0.1:9292?key=path_to_key&cert=path_to_cert'

# Instead of “bind 'ssl://127.0.0.1:9292?key=path_to_key&cert=path_to_cert'” you
# can also use the “ssl_bind” option.
#
# ssl_bind '127.0.0.1', '9292', { key: path_to_key, cert: path_to_cert }
```

We will be using the `pumactl` command to control [Puma][Puma] processes. Now to start the OpenBEL API (and [Puma][Puma]) using the `pumactl` command like so:

`pumactl -F puma_config.rb`

## Init script

Now we need a simple init script that issues *start*, *stop*, *restart*, and *status* commands to `pumactl`.

*puma-init*
```bash
#!/bin/sh

# Export OpenBEL API configuration file. Read by the OpenBEL API application.
export OPENBEL_API_CONFIG_FILE=/opt/openbel-api/openbel-api-config.yml

# Set the Puma server configuration file.
PUMA_CONFIG_FILE=/opt/openbel-api/puma_config.rb

# Export JRuby and GEM paths.
export JRUBY_HOME=/opt/jruby-9.0.4.0
export GEM_HOME=/opt/jruby-gems
export GEM_PATH=/opt/jruby-gems
export PATH="$GEM_HOME/bin:$JRUBY_HOME/bin:$PATH"

status() {
    echo "Reporting status of the Puma HTTP server."
    pumactl -F "$PUMA_CONFIG_FILE" status
}

start() {
    echo "Starting the Puma HTTP server."
    pumactl -F "$PUMA_CONFIG_FILE" start &
}

stop() {
    echo "Stopping the Puma HTTP server."
    pumactl -F "$PUMA_CONFIG_FILE" stop
}

restart() {
    echo "Restarting the Puma HTTP server."
    pumactl -F "$PUMA_CONFIG_FILE" restart
}

case $1 in
  status|start|stop|restart) "$1" ;;
esac
```

Move the *puma-init* init script to your preferred location (e.g. `/usr/bin/puma-init`).

## Systemd service

Now we need to add a Systemd service at `/etc/systemd/system/puma.service`.

*puma-service*
```ini
[Unit]
Description=Puma (Ruby HTTP server)

[Service]
Type=oneshot
ExecStart=/usr/bin/puma-init start
ExecStop=/usr/bin/puma-init stop
ExecStatus=/usr/bin/puma-init status
ExecRestart=/usr/bin/puma-init restart
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
Now we need to enable the `puma.service` service if we want to start [Puma][Puma] on system boot.

`systemctl enable puma.service`

To control the service:

*Start*

`systemctl start puma.service`

*Stop*

`systemctl stop puma.service`

*Restart*

`systemctl restart puma.service`

*Status*

`systemctl status puma.service`

[Systemd]: http://freedesktop.org/wiki/Software/systemd/
[Puma]: http://puma.io/