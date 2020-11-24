## Components

- **Streams HTTP Gateway** _(writes data to the Tangle in the [iot2tangle format](https://github.com/iot2tangle/Keepy/wiki/The-I2T-Json-standard))_
- **Streams Decoder** _(reads data from the Tangle from a specified channel)_
- **QR Code Reader** _(scans the QR code of a package to identify the package)_
- **Drop sensor** _(lives inside the delivery box, registers drops of the package via its accelerometer and sends messages to the Streams Gateway)_
- **Argos backend** _(fetches data via the Streams Decoder, determines the state of a delivery (state machine), opens connections to the QR Code Reader and the frontend for visualization)_
- **Argos frontend** _(visualizes all data from the backend, waits for user interaction)_

## Schema

[[https://github.com/daniel-mader/argos-delivery/blob/master/assets/connection_schema.png]]

## Technology stack

The [Streams-HTTP-Gateway](https://github.com/iot2tangle/Streams-http-gateway) and the [Streams Decoder](https://github.com/iot2tangle/streams-decoder) are used as they are provided and have not been further modified.
[Keepy](https://github.com/iot2tangle/Keepy) is not yet used in this project, but could be part of future improvements.

### Technology artifacts developed during the Hackathon

- Argos backend

  - Node.js (v15.1.0) with TypeScript
  - modules used: express, websockets, js-sha3, xstate, ...
  - fully dockered

- Argos UI

  - React (v17) with TypeScript and Material UI
  - fully dockered

- QR Code Reader

  - Raspberry Pi (Model 4B, but also works on Model 1B+)
  - Python 3
  - image processing libraries: opencv, pyzbar, ...

- Bosch XDK 110

  - logic is developed using the [Eclipse Mita](https://www.eclipse.org/mita) language
  - only using the accelerometer sensor for this project
  - indicator lights (yellow, red) for state and activity
