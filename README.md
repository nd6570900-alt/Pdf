# Image to PDF (iOS + Android)

Pick JPG/PNG images, order them, and turn them into one PDF. Everything runs on the phone.

## Run it
You need Node.js (22.13+ or 24.3+) on your computer. In the folder where you unzipped this:

    npx create-expo-app@latest MyPdfApp --template blank
    cp ImageToPdf/App.js ImageToPdf/pdf.js MyPdfApp/
    cd MyPdfApp
    npx expo install expo-image-picker expo-image-manipulator expo-file-system expo-sharing react-native-safe-area-context
    npm install pdf-lib
    npx expo start

On Windows use `copy ImageToPdf\App.js MyPdfApp\` and `copy ImageToPdf\pdf.js MyPdfApp\`.

Then scan the QR code with the Expo Go app. If Expo Go says the project is
incompatible (its store version can lag behind new Expo releases), use an
emulator instead: press `a` (Android Studio) or `i` (Mac with Xcode).

## Build installable apps
    npx eas-cli@latest build --platform android
    npx eas-cli@latest build --platform ios

This needs a free Expo account. iPhone device builds and the App Store need a paid
Apple Developer account; Google Play needs a Google Play developer account.

## Notes
- Images longer than 2500 px on a side are shrunk (change MAX_SIDE in App.js).
- JPGs are re-saved at 90% quality.
