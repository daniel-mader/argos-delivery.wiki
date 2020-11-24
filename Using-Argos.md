# Usage

As we now have everything installed, now comes the fun part ...

### New channel

Make sure the backend is running, as well as an instance of `streams-decoder` and a `streams-http-gateway` (it doesn't matter if you have them on your local network or somewhere in the cloud).

Go to the frontend and refresh the page. Wait a few seconds and a new Channel ID should be displayed in the field.

### Scan QR code

1. Connect to your Raspberry Pi via ssh and run `python3 scanner.py 192.168.1.2` where you specify the IP of the computer that runs your backend.

2. After a short camera warm-up period you should see messages like these: `> Sending video frame ...`

3. Your Raspberry now streams the video to the Argos backend which will pass it on to the frontend via websockets for you to see.

4. Position the camera to scan the QR code on your package.

5. After a successful QR code detection, refresh the frontend again.
   A message should appear that registers your delivery as active.

### Go crazy!

Now handle the package with care ... **or don't!** ;-)

_As asynchronous data polling is currently not implemented, you need to refresh the frontend from time to time to fetch the latest data from the Tangle via the Streams Decoder. Be aware that this can take some seconds (Argos is currently not supporting Keepy yet, but might in the future)._

> Debug hint: if take a look inside the package and see the red light is active on the XDK, it means that at least one drop has been registered and everything is working as expected.

### Registered Drops

You should now see at least one drop of the package along with a timestamp and a geolocation (which is currently a fake location in our scenario as the XDK doesn't have a GPS sensor on board). We would need additional sensors to track the GPS location.

> You can verify the data being displayed by the frontend by clicking `VIEW ON TANGLE`.

### Finish the delivery

If you haven't damaged the package too hard, the QR code should still be readable, so scan it again to complete the delivery.
