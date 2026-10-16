## Testing a client connection

You can set up a client in a test by using `setupClient`. setupClient does all the hard work of setting up a client in ViTest and cleaning it back up after the test is done for you.

Spies are exposed, so you can to wait for the client to have fully connected to the server before you start the rest of your test.

```typescript
import { setupClient } from "@joue-bien/rtp-midi-transport/testing";

const {
  getCurrentClient,
  clientStartUpOnSpy,
  clientOnSpy,
  connectAndWaitForClockDone,
} = setupClient();

describe("testing", () => {
  it("does a thing", () => {
    const client = getCurrentClient();
    await client.connect();
  });
});
```

`Note: The underlying transport uses "setTimeout" and "clearTimeout" internally. If you use fake timers you will need to run time forward for the internal "setTimeout"'s to resolve.`

## Testing a server connection

```typescript
const { getCurrentServer, serverOnSpy, serverCleanUp } = setupServer();
```

## Using `sendAndWaitFor`
