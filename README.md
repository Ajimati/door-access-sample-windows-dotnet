# Notes on Secure Door Access Control, built with Windows C# .NET

Grant building and room access with on-premise face recognition and anti-spoofing.

Start here if you need secure door access control in a Windows (C# .NET) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## Key features

- Turnstile and door controller integration
- 1:N identification against an enrolled staff list
- Fully on-premise, no cloud dependency
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8092, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Keep the engine files next to the built executable so the app finds them at startup.

## What you need

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive Windows SDK package

## Where this fits

Access decisions depend on an enrolment list. Keep that list on the on-premise server and make the allow or deny call there, not in the browser or on the door panel.

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## What's inside

```
door-access-sample-windows-dotnet/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/FaceVerifier.cs
├── SecureDoorAccessControl.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows).
