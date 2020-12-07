# Using the config

BlockModNames stores its config file in `config/blockmodnames.json`

Example config:
```json
{
  "entries": [
    {
      "type": "EXACT",
      "value": "vanilla"
    },
    {
      "type": "REGEX",
      "value": "forg.*"
    }
  ]
}

```
`EXACT` kicks the player if and only if the client's mod name is equal to the value in `value`.  
`REGEX` kicks the player if the client's mod name matches the regular expression in `value`. 
