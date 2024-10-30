Create: Tramways' configuration is stored in the JSON format. The JSON file can be found at `.minecraft/config/tramways-config.json`.

## The default configuration

```json
{
  "trains": {
    "*": {
      "announcer": "en-GB-SoniaNeural",
      "messages": {
        "AT_STATION": ["This is, $current. This tram is for, $end. The next stop is, $next, $next_extra."],
        "AT_TERMINUS": ["This is, $current. This tram terminates here."],
        "AFTER_STATION": ["This tram is for, $end. The next stop is, $next, $next_extra."],
        "PRE_TERMINUS_AT_STATION": ["This is, $current. The next stop is, $next, $next_extra, which is the last stop."],
        "PRE_TERMINUS_AFTER_STATION": ["The next stop is, $next, $next_extra, which is the last stop."]
      }
    }
  },
  "stations": {
    "*": {
      "alias": null,
      "extra": null,
      "announcer": "en-GB-SoniaNeural",
      "messages": {
        "WITHOUT_PLATFORM": ["The next train to arrive will be a $train_name service to $destination."],
        "WITH_PLATFORM": ["The next train to arrive at platform $platform will be a $train_name service to $destination."]
      }
    }
  }
}
```