## Setting up auto match getting (from [The Blue Alliance](https://www.thebluealliance.com/))
In order to get all of the matches for your competition:
1. Modify the `lib/generate_matches_json.dart` file to use your TBA API Key here:
```dart
  const String tbaAPIKey =
      "<APIKEY>"; // example value, replace to use in your own project
```
2. run the 
```bash
dart run lib/generate_matches_json.dart
``` 
command in your cli, and the matches.json file will be downloaded into your project