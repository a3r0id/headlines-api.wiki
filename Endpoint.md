# Endpoint

> `https://headlines.recon.us.com/api/v1/`

# GET Actions

> ### `current`
>> Gets current headlines.
>> Example: `https://headlines.recon.us.com/api/v1/?action=current`

> ### `history`
>> Queries past headlines.
>> Searching historically required extra URL parameters:
>>> Search-Type | search={$type} | Possible Values: "date", "content", "headline", "source", "hash".
>>> Search-Value | value={$value} | {your search}
>> Example: `https://headlines.recon.us.com/api/v1/?action=history`



