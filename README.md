# Boat HIN Decoder

Decode a boat's Hull Identification Number (HIN) and look up its manufacturer, offline, on iOS and Android.

## Features

- Decodes all three U.S. Coast Guard HIN formats (straight year, model year, current)
- Manufacturer lookup from 16,217 bundled Coast Guard MIC records
- Input validation with plain-language correction messages
- Works without a network connection
- FAQ screen explaining each HIN format

## Tech stack

- Flutter / Dart (SDK 3.1.5+)
- State management: `flutter_bloc` (Cubit)
- Routing: `go_router`
- Models: `equatable`
- Other: `url_launcher`, `package_info_plus`, `device_info_plus`, `permission_handler`, `styled_text`, `google_fonts`, `flutter_native_splash`

## Getting started

### Prerequisites

- Flutter SDK installed (`flutter doctor` passes)
- Xcode for iOS builds, Android Studio for Android builds

### Install and run

```bash
git clone https://github.com/AllyTechEngineering/hull_identification_number_production.git
cd hull_identification_number_production
flutter pub get
flutter run
```

### Build for release

```bash
flutter build ios --release
flutter build appbundle --release
```

## Usage

1. Enter the 12-character HIN from the boat's transom.
2. Tap **Decode HIN**.
3. Read the decoded fields (manufacturer code, serial number, production month and year, model year) and the manufacturer details.
4. Tap **Clear HIN** to start over. Use the FAQ icon for help identifying the format.

## Project structure

```
lib/
├── blocs/          # HinDataCubit, MicDataCubit and states
├── models/         # HIN, MIC and error models
├── repositories/   # MicRepository (manufacturer data access)
├── screens/        # Home, FAQ, About
├── utilities/      # Validator, decoder, theme, layout helpers
└── mic_data/       # Bundled Coast Guard MIC database (JSON)
assets/             # Format diagrams, backgrounds, splash
```

## Testing

```bash
flutter test
```

## Data source

Manufacturer records are from the U.S. Coast Guard Manufacturer Identification Code (MIC) database.

## Privacy

No accounts and no data collection. All decoding and lookups run on the device.

## License

Released under the [MIT License](LICENSE).

## Author

Bob Taylor · AllyTech Engineering
