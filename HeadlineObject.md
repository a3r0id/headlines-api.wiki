# Definition 

-----
> __dataNode__ | *integer*

Integer noting the data source from which the curator found this headline.
- `Various Social Media = 0`
- `Twitter API          = 1`
- `*Outsourced          = 2`
- `Yahoo News           = 3`

-----
> __hash__ | *string*

A unique hash generated for the headline. In future revisions, this may be used for querying headlines.

-----
> __text__ | *string*

The centerpiece of the headline, or essentially, THE headline. Note: All sources have *some* `text`, not all sources provide `content`.

-----
> __link__ | *string* or *null*

A link to the headline/trend. Not provided by all sources and can be `null`.

-----
> __pubDate__ | *string*

UTC timestamp from which the headline was published by the source.

-----
> __source__ | *string* or *null*

String noting the source of the headline. Currently, some sources may not be available, and will be `null`.

-----
> __mediaUrls__ | *array => string[]*

Array listing media URL's that pertain to the headline.

-----
> __content__ | *string* or *null*

Long-form version of `text`. Depending on the source, this may be `null`.

-----
> __kwargs__ | *object*

Currently serves as a metadata object for certain sources.
Example - Twitter:
```json
            "kwargs": {
                "tweet_volume": 91528,
                "query": "%23itshappening"
            }
```

-----
> __sentiment__ | *object => SentimentObject*

A Sentiment Analysis ([SentimentObject]()) of the text/content/external sources of the headline.



