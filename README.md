# Bifrost P2P Transfer

Expo and React Native app for encrypted peer-to-peer file transfers using WebRTC and Socket.IO signaling.

WebRTC handles the peer connection. Socket.IO supplies signaling, and the Expo app includes native Android and iOS projects. Use a development build because the app depends on native WebRTC modules.

## Run locally

```sh
npm ci
npm run android
```

For iOS, run `npm run ios` from a Mac with Xcode. Configure a Socket.IO signaling endpoint for pairing devices.
