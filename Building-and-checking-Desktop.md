If you are here to use Desktop, start with [Installing](https://github.com/Concord-Voice/Desktop/wiki/Installing). If you want to check a change locally, start in the Desktop repository. The server runs separately.

## Check a local change

Use Node.js 24 and the checked-in lockfile. From the root of a Desktop checkout, run:

```sh
cd desktop
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

Type checking checks the TypeScript contracts. The tests exercise client behavior. The build creates the renderer, preload, and main-process outputs. A passing build does not establish that a microphone, a native capture module, or a platform installer works on the target machine.

Use the [desktop workspace README](https://github.com/Concord-Voice/Desktop/blob/main/desktop/README.md) for development launch instructions. Use the [test guide](https://github.com/Concord-Voice/Desktop/blob/main/desktop/tests/README.md) to find the suite that exercises the behavior you changed.

## Follow a feature to its owner

| What you are investigating | Where to start |
| --- | --- |
| Sign-in, service isolation, native permissions | Use the [Desktop architecture](https://github.com/Concord-Voice/Desktop/blob/main/docs/architecture.md) to trace main-process, preload, and renderer ownership. |
| A layout or stale UI state | Check the renderer [state guide](https://github.com/Concord-Voice/Desktop/blob/main/desktop/docs/STATE_MANAGEMENT.md) and the store for that feature. |
| Messages appear late or twice | Trace the event through the [WebSocket service](https://github.com/Concord-Voice/Desktop/blob/main/desktop/src/renderer/services/messaging/websocketService.ts) and chat store. |
| A window share loses sound | Check the [audio capture module](https://github.com/Concord-Voice/Desktop/blob/main/desktop/native/concord-audiocap/README.md) and the relevant OS support in [Calls and screen sharing](https://github.com/Concord-Voice/Desktop/wiki/Calls-and-screen-sharing). |
| A release or an update differs from the build | Read the [release procedure](https://github.com/Concord-Voice/Desktop/blob/main/docs/release.md) to separate unsigned build artifacts from published packages. |

## Before you distribute an integration or send a contribution

Use the [Add-on and Integration Permission](https://github.com/Concord-Voice/Desktop/blob/main/ADD-ON-PERMISSION.md) for the published terms for integrations. Review the [project license](https://github.com/Concord-Voice/Desktop/blob/main/LICENSE) when you distribute or modify Concord Voice itself. For commercial use, consult the [commercial license](https://github.com/Concord-Voice/Desktop/blob/main/docs/legal/commercial-license.md). Contributors can read the [contributor agreement](https://github.com/Concord-Voice/Desktop/blob/main/docs/legal/contributor-license-agreement.md) before sending a change.

The separate [concord-bridge workspace](https://github.com/Concord-Voice/Desktop/blob/main/tools/concord-bridge/README.md) has its own install and checks. It is development tooling. Desktop users do not need it to connect to a service.
