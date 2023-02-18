# __Definition__

| Field | Type | Description |
| --- | --- | --- |
| __timestamp__ | *string* | UTC timestamp of the last update. |
| __interval_time_seconds__ | *integer* | Update interval time in seconds. This can be added to the timestamp to get the next update time. |
| __major_headlines__ | *[HeadlineObject](https://github.com/a3r0id/headlines-api/wiki/HeadlineObject)[]* | Headlines that are found by the curator to be most popular/important are included in this array. |
| __headlines__ | *[HeadlineObject](https://github.com/a3r0id/headlines-api/wiki/HeadlineObject)[]* | All headlines that are found by the curator are included in this array. |

__Important Note__: *Headlines that are included in the `major_headlines` array will also be included in the default `headlines` array.*
