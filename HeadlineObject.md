# Definition 


| Field | Type | Description |
|-------|------|-------------|
| **dataNode** | *integer* | Integer noting the data source from which the curator found this headline. - `Various Social Media = 0` - `Twitter API = 1` - `*Outsourced = 2` - `Yahoo News = 3` |
| **hash** | *string* | A unique hash generated for the headline. This may be used for querying past headlines. |
| **text** | *string* | The centerpiece of the headline, or essentially, THE headline. Note: All sources have *some* `text`, not all sources provide `content`. |
| **link** | *string* or *null* | A link to the headline/trend. Not provided by all sources and can be `null`. |
| **pubDate** | *string* | UTC timestamp from which the headline was published by the source. |
| **source** | *string* or *null* | String noting the source of the headline. Currently, some sources may not be available, and will be `null`. |
| **mediaUrls** | *string[]* | Array listing media URL's that pertain to the headline. |
| **content** | *string* or *null* | Long-form version of `text`. Depending on the source, this may be `null`. |
| **kwargs** | *object* | Currently serves as a metadata object for certain sources. Example - Twitter: ```json "kwargs": { "tweet_volume": 91528, "query": "%23itshappening" } ``` |
| **sentiment** | *([SentimentObject](https://github.com/a3r0id/headlines-api/wiki/SentimentObject))* | A Sentiment Analysis ([SentimentObject](https://github.com/a3r0id/headlines-api/wiki/SentimentObject)) of the text/content/external sources of the headline. |
____________________________________________________