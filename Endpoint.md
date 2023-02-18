# Endpoint

> `https://headlines.recon.us.com/api/v1/`


# Parameters

## __current__
> Gets current headlines.
> Example: `https://headlines.recon.us.com/api/v1/?action=current`

## __history__
> Queries past headlines.

### __Searching historically requires extra URL parameters:__

#### __search__
> Possible Values: "date", "content", "headline", "source", "hash".

#### __value__
> The value to search for.
----

> Example: `https://headlines.recon.us.com/api/v1/?action=history&search=headline&value=biden`
