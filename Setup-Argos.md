# Setup

## Hardware preparations

### What you'll need

- 1x XDK 110
- 1x Raspberry Pi with camera (either the official camera module or a simple USB Webcam)
- Laptop or computer
- 1x cardboard box (simply take one of the many boxes you have laying around)

### Preparations

- Print out the [QR code](https://github.com/daniel-mader/argos-delivery/assets/argos_f4a23e35.png) or have it ready on your phone ... printing it out is more fun though! ;)
- Apply the printed out QR code to the cardboard box.

## Software installation

### QR Code scanner (Raspberry Pi)

The newer the Pi, the better the image quality will be. (I have tested with an older Model 1B+ which also works.)

**Note:** _If you do not have a Raspberry with a camera attached to it, you can mock the request via curl._

```bash
curl --location --request POST '192.168.178.28:8080/sensor_data'\
--header 'Content-Type: application/json'\
--data-raw '{ "iot2tangle": [ { "sensor": "QR Code Reader", \
"data": [ { "qr": "argos_f4a23e35" } ] } ], \
"device": "RASPBERRY_PI", "timestamp": 1558511111 }'
```

If you have a Raspberry Pi:

1. Install Python 3.x (I won't go into detail here on how to do that as it is a pretty standard task)
2. Copy the folder named `raspberry-pi` from the argos repository onto your Pi:

```bash
cd argos-delivery
scp -r raspberry-pi pi@192.168.1.25:~/argos-delivery
```

3. Log in to your Pi and switch to the newly created `raspberry-pi` folder

4. Install some image libraries

(TODO: refactor)

```bash
sudo apt-get install python3-pip # install pip for python3
sudo apt-get install python3-venv # install venv

# source: https://github.com/jabelone/OpenCV-for-Pi
sudo apt-get install libtiff5-dev libjasper-dev libpng12-dev # cv images
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev # cv videos
sudo apt-get install libzbar0 # for pyzbar qr code detection

# not needed?
#sudo apt-get install libqt4-test python3-sip python3-pyqt5 libqtgui4 libjasper-dev libatlas-base-dev # needed for cv
#sudo apt-get install libilmbase-dev libopenexr-dev libgstreamer1.0-dev # needed for cv

python3 -m venv env # create a new virtual environment
source env/bin/activate # activate the environment
pip3 install -r requirements.txt # install the dependencies
```

Manually:

```bash
pip install websockets requests pyzbar imutils opencv-python
```

### Flashing the XDK

- Open the XDK Workbench and go to `New > Project ... > XDK > Eclipse Mita Project` and call it `argos-delivery`.
- Now replace the file `application.mita` with the file found in the repo under `xdk-110/application.mita`
- enter your WiFi credentials under `setup network`

```
setup network : WLAN {
    authentication = Personal(psk='your-wifi-password');
    ssid = 'your-wifi-name';
}
```

- Attach your XDK to your computer and turn it on
- Right-click on project root folder, hit `clean project`, then `build project`, then `Flash`
- (feel free to make any changes to the logic in `application.mita`, but be sure to repeat step 2)

Once your XDK has finished flashing, the yellow light should be blinking. This indicates that the device is active.
On a drop, the red light should turn on and stay on to indicate it has been dropped. This is mainly for debugging purposes. If the red light is on, it means that the XDK has registered _at least one_ significant drop. You can turn the red light off again by pressing Button 1 on the device.

### Argos business logic (backend & frontend)

For the Argos logic itself, we'll make it a little easier:

```bash
docker-compose build --build-arg CACHEBUST=$(date +%s)
docker-compose up

# if you're on macOS or Linux, you can alternatively run:
chmod +x run.sh
./run.sh
```

Browse to `localhost:3000` and you should be welcomed by the Argos frontend that will look like so:

[[https://github.com/daniel-mader/argos-delivery/blob/master/assets/screenshots/no_events.png]]

Alternatively -- if that doesn't work or you don't have Docker installed -- you can go to the folder `argos-backend` and run `yarn install`, followed by `yarn start`. Same applies for the `argos-frontend`. Choosing this way, you would need to have Nodejs installed yourself.
