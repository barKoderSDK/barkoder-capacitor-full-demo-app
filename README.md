# barKoder Capacitor Barcode Scanner SDK

Add native, enterprise-grade barcode scanning to **Capacitor applications for Android and iOS** with the official barKoder Capacitor plugin. The plugin bridges Capacitor web apps (React, Vue, Angular, Ionic or plain JavaScript) to the barKoder native scanning engine so developers can build fast barcode capture directly into logistics, retail, manufacturing, automotive, identity and inventory workflows.

barKoder supports common 1D and 2D symbologies together with advanced modes for difficult real-world barcodes, multi-code capture and specialized data capture.

## Quick links

- **Capacitor Barcode Scanner SDK:** [https://barkoder.com/barcode-scanner-sdk/frameworks/capacitor](https://barkoder.com/barcode-scanner-sdk/frameworks/capacitor)
- **npm package:** [https://www.npmjs.com/package/barkoder-capacitor](https://www.npmjs.com/package/barkoder-capacitor)
- **Installation guide:** [https://barkoder.com/docs/v1/capacitor/capacitor-installation](https://barkoder.com/docs/v1/capacitor/capacitor-installation)
- **Examples:** [https://barkoder.com/docs/v1/capacitor/capacitor-examples](https://barkoder.com/docs/v1/capacitor/capacitor-examples)
- **API reference:** [https://barkoder.com/docs/v1/capacitor/capacitor-sdk-api-reference](https://barkoder.com/docs/v1/capacitor/capacitor-sdk-api-reference)
- **Full demo app:** [https://github.com/barKoderSDK/barkoder-capacitor-full-demo-app](https://github.com/barKoderSDK/barkoder-capacitor-full-demo-app)
- **Free trial:** [https://barkoder.com/trial](https://barkoder.com/trial)

## Key capabilities

barKoder is designed for production barcode capture workflows where speed and decode reliability matter. Depending on the license and configuration, the SDK supports capabilities such as:

- 30+ 1D and 2D barcode symbologies, including QR Code, Data Matrix, PDF417, Code 128, Code 39, EAN/UPC, Aztec, DotCode and GS1 formats
- [Direct Part Marking (DPM) scanning](https://barkoder.com/barcode-scanner-sdk/dpm) for difficult Data Matrix codes on metal, plastic and other industrial surfaces
- [Batch MultiScan](https://barkoder.com/barcode-scanner-sdk/batch-multiscan) for decoding multiple barcodes in a single camera view
- [VIN barcode scanning](https://barkoder.com/barcode-scanner-sdk/vin-scanning) for automotive workflows
- [MRZ scanning](https://barkoder.com/barcode-scanner-sdk/mrz) for passports, ID cards and travel documents
- Continuous scanning, image/gallery scanning and configurable regions of interest
- Advanced decoding for damaged, deformed, low-quality and blurry barcodes
- On-device scanning for normal mobile scanning workflows

For the complete feature set and platform-specific configuration options, use the official documentation linked below.


## Installation

Install from npm:

```bash
npm install barkoder-capacitor
npx cap sync
```

or Yarn:

```bash
yarn add barkoder-capacitor
npx cap sync
```

Import the plugin in your Capacitor app code:

```javascript
import { Barkoder } from 'barkoder-capacitor';
```

Complete the Android and iOS native setup described in the [Capacitor installation guide](https://barkoder.com/docs/v1/capacitor/capacitor-installation). Camera access requires the appropriate permissions on each platform; on iOS, include `NSCameraUsageDescription` in `Info.plist`.

## Examples

Use the official resources for current integration patterns:

- [Capacitor examples](https://barkoder.com/docs/v1/capacitor/capacitor-examples)
- [Capacitor API reference](https://barkoder.com/docs/v1/capacitor/capacitor-sdk-api-reference)
- [Full Capacitor demo app](https://github.com/barKoderSDK/barkoder-capacitor-full-demo-app)

## Trial license

You can evaluate barKoder in your own application with a free trial license:

**[Get a free barKoder SDK trial](https://barkoder.com/trial)**

The SDK can be initialized without a valid license for integration testing, but decoded results may be partially masked or marked as unlicensed. Use a valid trial or production license for complete results and licensed functionality.

Do not publish a trial license in a production application or public source repository.

This app reads the key from `VITE_BARKODER_LICENSE_KEY`: copy `.env.example` to `.env` and put your key there. `.env` is not committed.


## Support

Need help with integration or testing?

- Documentation: [https://barkoder.com/docs/v1/home](https://barkoder.com/docs/v1/home)
- Technical support: [support@barkoder.com](mailto:support@barkoder.com)
- Sales and licensing: [sales@barkoder.com](mailto:sales@barkoder.com)

## License

This app's code is under the MIT license (see the `LICENSE` file). Use of the barKoder SDK itself is subject to the applicable barKoder license agreement.
