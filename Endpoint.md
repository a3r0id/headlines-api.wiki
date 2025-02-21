# __Endpoint__

> `https://headlines.gromspace.com/api/v1/`


# __Parameters__

## __current__
Gets current headlines.

| Parameter | Description |
| --- | --- |
| __current__ | Returns current headlines from within the last 20 minutes. |

> Example: `https://headlines.gromspace.com/api/v1/?action=current`

> Latest headlines can also be found at `https://headlines.gromspace.com/headlines.json`

## __history__
Queries past headlines.

| Parameter | Description |
| --- | --- |
| __history__ | Indicates that you want to query past headlines. |
| __search__ | The field to search. Possible Values: "date", "content", "headline", "source", "hash". |
| __value__ | The value to search for. |

> Example: `https://headlines.gromspace.com/api/v1/?action=history&search=headline&value=some%20value`
