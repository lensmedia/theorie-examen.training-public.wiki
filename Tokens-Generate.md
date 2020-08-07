Returns a new transaction with the specified amount of tokens. If no amount is specified (`https://theorie-examen.training/api/v1/tokens/generate`) the default of 1 token is returned. Though this value is not set in stone so you might want to specify the amount anyways just to make it static.

`GET https://theorie-examen.training/api/v1/tokens/generate/{amount}`

## Response

Returns an array of [`Token`](Models:-Token) under the tokens root property.

```js
{
    "tokens": [
        {
            "token": "7a789977b26f403ea8177fe301cb24ef",
            ...
        },
        {
            "token": "adc06c5d0a26429c81c3061a472bfee4",
            ...
        },
        {
            "token": "35e5402c3279475db828b05ecf1334fd",
            ...
        },

        ...

    ]
}
```

