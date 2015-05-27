### Initial Creation.

Used Ruby Version Manager (rvm) version 1.19

Created gemset "fh" under ruby 2.0

rvm use 2.0
rvm gemset create fh

mkdir <project name>

cd <project name>
echo fh > .ruby-gemset
echo 2.0 > .ruby-version

Install rails 4.0 to gemset fh
gem install rails 4.0

<em>Database</em>

Redis DB is used for short-term database needs.

Main database is MongoDb using MongoMapper.

<em>Initial model creation</em>

rails generate mongo_mapper:model <model> <key:type ...>

<em>Initial framework</em>

Used rails built-in scaffolding for initial framework:
rails generate scaffold <model> <key:type ...>

NOTE: The scaffold-generated code uses the blah.update() method in the "update"
controller action method. This is a private method in MongoMapper and it was
manually replaced with the blah.set() method.

### Utility

#### Serial IO with the 'serialport' gem

NOTE: ruby-serialport seems to conflict with serialport, so find and delete
ruby-serialport directories in the 2.0@fh gemset directory.

miniterm.rb is used as a model for the drivers:

    #! /usr/bin/env ruby
    #
    # miniterm.rb modified to run as a script and to also cast the port argument as
    # a string rather than integer.
    
    require 'serialport'
    
    if ARGV.size < 4
      STDERR.print <<EOF
          Usage: ruby #{$0} portpath bps nbits stopb
    EOF
      exit(1)
    end
    
    sp = SerialPort.new(ARGV[0], ARGV[1].to_i, ARGV[2].to_i, ARGV[3].to_i, SerialPort::NONE)
    sp.read_timeout = 0
    
    open("/dev/tty", "r+") { |tty|
      tty.sync = true
      Thread.new {
        while true do
          tty.printf("%c", sp.getc)
        end
      }
      while (l = tty.gets) do
        sp.write(l.sub("\n", "\r"))
      end
    }

#### Real-time data collection

Managed by script drivers in /bin directory.

Initiated by
(REF: http://stackoverflow.com/questions/11982057):

    Process.detach( pid = spawn( "bin/<script name>" )

Terminated by 

    Process.kill( 'TERM', pid )

"pid" is stored as a key in the model associated with the driver. Actually,
this is exactly what redis is for and should be used instead.

NOTE: Since the APRS and GPS device drivers need to create points via an API
rather than form input, We have to bypass the Rails authenticity token
machinery for the POST (create) method in the points_controller.

Also, since tracking devices (location_devices, beacons) have a dedicated point
document associated with them, they have point initialization method invoked
in after_create and as such, the 'new' method won't initilize, so the 'create'
method must be called instead.

#### Device Management
Detecting a particular device (APRS receiver, GPS, etc.) should be possible through device binding:

[http://unix.stackexchange.com/questions/66901/how-to-bind-usb-device-under-a-static-name](http://unix.stackexchange.com/questions/66901/how-to-bind-usb-device-under-a-static-name)

#### Hardware Drivers
##### Garmin GPS18XUSB
The gpsbabel program is able to post real-time data output in various formats from this unit from the command line. The driver spawns a tty connected to the gpsbabel process in order to intercept its output data, parse it and post it to the server.

gpsbabel must be compiled from source under linux. Per installation instructions at

http://www.gpsbabel.org/htmldoc-development/Source.html

    sudo apt-get install libqt4-core libqt4-dev libusb-dev
    ./configure && make
    sudo cp gpsbabel /usr/local/bin/

This will make gpsbabel available from the command line, but the usb: option for the Garmin GPS18X USB requires it to be run as root if the usb kernel module is enabled. This can be fixed per:

http://sourceforge.net/p/qlandkartegt/mailman/qlandkartegt-users/thread/20120501195315.6be61fc8@max/

(the Herbert Kaminski response)

Create the file: /etc/udev/rules.d/51-garmin.rules and add the single line:

    SUBSYSTEM=="usb", ATTR{idVendor}=="091e", ATTR{idProduct}=="0003", MODE="0660", GROUP="plugdev"

You also need to blacklist the kernel usb driver by adding the file /etc/modprobe.d/garmin-blacklist.conf with the single line

    blacklist garmin_gps

You could probably restart things from the command line, but just re-boot and then you should be able to run the command:

    gpsbabel -T -i garmin,get_posn -f usb:

as a normal user.

#### Deployment
Prior to running in production mode, assets must be pre-compiled. This process copies and renames items from app/assets to public/assets. This includes the entire map tiles cache which was made part of the rails assets to avoid having to figure out the cross-platform blocking by rails. This makes the pre-compiling very time consuming and doubles the space required by the cache.

The map tile cache is kept in the 'app/assets/images/map.tiles' directory. Further, to avoid rails having to keep track of the thousands of directories in the cache, 'app/assets/image/map.tiles' was made a soft link to another location.

So, until cross-platform blocking can be overcome and a separate local tile server deployed, a lengthy pre-compile process must be tolerated to use production mode.

Pre-compiling is accomplished with:

`RAILS_ENV=production bundle exec rake assets:precompile`

If the 'thin' server is to be used, the 'serve_static_assets' flag in 'config/production.rb' must be set as well:

`config.serve_static_assets = true`

If Apache is used, this is automatic and the flag must remain 'false'.