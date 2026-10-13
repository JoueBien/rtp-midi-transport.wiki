# Overview

The library supports operating in both a server (Master) and client (Slave) modes. This library doesn't use the standard RTP Slave and Master nomenclatures. Apple's version on the standard has dedicated operation modes which are better describe as server and client. The original RTP Midi specification more or less is a bunch of network ports screaming into the void where it's original naming makes some sense.

The server is responsible for:
- keeping track of the surfaces state.
- updating multiple clients of state changes.
- updating internal state based on messages sent from clients.

The clients are responsible for:
- listening to the server's state changes.
- telling the server if any state needs to be changed.

A client can only have one connection. A server can have multiple clients.

Communication for RTP Midi is done over two UDP ports. The first one (defaults to 5000) is used for sending control messages and the second one (defaults to 5001) for midi messages and clock sync messages. The RTP Midi specification expects the first and second ports are sequential with the second port being one larger than the first. 

The RTP Midi specification expects the server and client to talk back and fourth over the same two ports. This is a silly choice and as such we ignore to make testing easy (can't open ports twice) and to respect the UDP return ports. Note that hardware in the wild hasn't made the same choice so with real hardware you will need to make sure the client and server are talking over the same ports.


# Transport as a Client

The connect function will ask on both UDP ports if the server can accept a new connection. Once the new connection is started the transport will start the clock sync and set up the clock pulse to keep the connection alive. 

If the connect function fails then the connection function will return a `Failure`.

```typescript 
const client = new MidiTransport({
  controlClient: {
    remotePort: 5000,
    responsePort: 5033,
  },
  messageClient: {
    remotePort: 5001,
    responsePort: 5034,
  },
  // The custom name of the client device.
  hardwareName: "Client",
  // A custom or shared abort controller 
  cleanUpController: new AbortController(),
});

// Connect to server and start clock pulse.
await client.connect();
```

## Sending control messages
You can send the following control messages:
- `CK` - Clock Message.
- `IN` - As if server can start reiving a new connection 
- `OK` - Accept connection message.
- `NO` - Reject connection message.
- `BY` - Tell the server the client no longer wants to receive messages.

```typescript
// Sending on the control port
await client.send({
  BY: {
    header: "BY",
    on: "control",
  },
});

// Sending on the message port
await client.send({
  CK: {
    header: "CK",
    timestamps: [timestamp.nowRTP64Bit()]
  },
});

```

## Sending midi messages

You can send midi messages using send function. The supported midi commands are:

| Channel Command | Value | | Long Command| Value |
| -- | -- | -- | -- | -- |
| NoteOff | 8 |   | SystemExclusiveStart | 240 |
| NoteOn | 9 |   | TimeCodeQuarterFrame | 241 |
| PolyphonicAftertouch | 10 |   | SongPositionPointer | 242 |
| ControlChange | 11 |   | SongSelect | 243 |
| ProgramChange | 12 |   | TuneRequest | 246 |
| ChannelAftertouch | 13 |   | TimingClock | 248 |
| PitchBend | 14 |   | Start | 250 |
|   |   |   | Continue | 251 |
|   |   |   | Stop | 252 |
|   |   |   | ActiveSensing | 254 |
|   |   |   | SystemReset | 255 |




```typescript
await client.send({
  midi: {
    header: "midi",
    data: [
      {
        [9]: {
          label: "NoteOn",
          command: 9,
          channel: 1,
          data: [123, 123],
        }
      },
    ],
    timestamp: timestamp.nowRTP32Bit()
  },
});
```

You can also send midi messages using the human readable annotated versions of the commands.
```typescript
// using annotated midi commands
await client.send({
  midi: {
    header: "midi",
    data: [
      {
        [NoteOn]: {
          label: "NoteOn",
          command: NoteOn,
          channel: 1,
          data: [123, 123],
        } satisfies MidiData[typeof NoteOn],
      },
    ],
    timestamp: timestamp.nowRTP32Bit()
  },
});
```

# Transport as a Server
You can create a server that will listen on two UDP ports. 
This will only start listening you will need to set up the accept/reject and clock logic after a successful listen started.

```typescript
const server = new MidiTransport({
  controlClient: {
    responsePort: 5033,
  },
  messageClient: {
    responsePort: 5034,
  },
  // The custom name of the server device.
  hardwareName: "Server",
  // A custom or shared abort controller
  cleanUpController: new AbortController(),
});

await server.listen();
```

## Responding control messages
You can respond to a client the following control messages:
- `CK` - Clock Message.
- `IN` - As if server can start reiving a new connection 
- `OK` - Accept connection message.
- `NO` - Reject connection message.
- `BY` - Tell the client the server no longer wants to send messages.

```typescript
// Sending on the control port
await server.respond({
  msg: {
    BY: { header: "BY", on: "control", token: 1234 },
  },
  to: {
    remoteAddress: "192.168.0.1",
    remotePort: 1234,
  },
});

// Sending on the message port
await server.respond({
  msg: {
    BY: { header: "BY", on: "message", token: 1234 },
  },
  to: {
    remoteAddress: "192.168.0.1",
    remotePort: 1234,
  },
});
```
## Responding midi messages

You can send midi messages using respond function. The supported midi commands are:

| Channel Command | Value | | Long Command| Value |
| -- | -- | -- | -- | -- |
| NoteOff | 8 |   | SystemExclusiveStart | 240 |
| NoteOn | 9 |   | TimeCodeQuarterFrame | 241 |
| PolyphonicAftertouch | 10 |   | SongPositionPointer | 242 |
| ControlChange | 11 |   | SongSelect | 243 |
| ProgramChange | 12 |   | TuneRequest | 246 |
| ChannelAftertouch | 13 |   | TimingClock | 248 |
| PitchBend | 14 |   | Start | 250 |
|   |   |   | Continue | 251 |
|   |   |   | Stop | 252 |
|   |   |   | ActiveSensing | 254 |
|   |   |   | SystemReset | 255 |


```typescript
await server.respond({
  msg: {
    midi: {
      header: "midi",
      data: [
        {
          9: {
            label: "NoteOn",
            command: 9,
            channel: 1,
            data: [123, 123],
          }
        },
      ],
      timestamp: timestamp.nowRTP32Bit()
    },
  },
  to: {
    remoteAddress: "192.168.0.1",
    remotePort: 1234,
  },
});
```

You can also send midi messages using the human readable annotated versions of the commands.
```typescript
// using annotated midi commands
await server.respond({
  msg: {
    midi: {
      header: "midi",
      data: [
        {
          [NoteOn]: {
            label: "NoteOn",
            command: NoteOn,
            channel: 1,
            data: [123, 123],
          } satisfies MidiData[typeof NoteOn],
        },
      ],
      timestamp: timestamp.nowRTP32Bit()
    },
  },
  to: {
    remoteAddress: "192.168.0.1",
    remotePort: 1234,
  },
});
```


# Listening for messages
Both the server and client can listen for control and midi messages.

## On a any message

## On a single message

## Wait for message

## On a midi message

## Wait for midi message

# Handling Errors

## On any error

## On single error

# Disconnecting
