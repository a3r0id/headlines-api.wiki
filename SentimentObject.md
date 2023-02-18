# __Definition__

| Field | Type | Description |
| --- | --- | --- |
| sentence | string | The sentence to be analyzed |
| overall_sentiment | string | The overall sentiment of the sentence |
| overall_sentiment_score | float | The overall sentiment score of the sentence |
| scores | [ScoresObject](#ScoresObject) | The sentiment [ScoresObject](#ScoresObject) for the sentence |
-----


# __ScoresObject__

| Field | Type | Description |
| --- | --- | --- |
| positive | float | The positive sentiment score |
| negative | float | The negative sentiment score |
| neutral | float | The neutral sentiment score |

-----
