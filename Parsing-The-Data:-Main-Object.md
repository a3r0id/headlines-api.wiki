# __Main response object__
```json
{
    "timestamp": "2022-07-07 09:51:49 UTC",
    "interval_time_seconds": 1200,
    "major_headlines": [...],
    "headlines": [...] 
}
```

# __Definition__

> __timestamp__ | *string*

UTC timestamp of the last update.


> __interval_time_seconds__ | *integer* 

Update interval time in seconds.


> __major_headlines__ | *array => [HeadlineObject](https://github.com/hostinfodev/smart-curator/wiki/Parsing-The-Data:-Headline-Object)[]*

Headlines that are found by the curator to be most popular/peculiar are included in this array.


> __headlines__ | *array => [HeadlineObject](https://github.com/hostinfodev/smart-curator/wiki/Parsing-The-Data:-Headline-Object)[]* 

All headlines that are found by the curator are included in this array.



__Important Note__: *Headlines that are included in the `major_headlines` array will also be included in the default `headlines` array.*
