# Xcel outages viewer

It frustrated me how the Xcel website loaded an entire map, since often when the power is out, Internet connections go out too, and not everywhere has good cell reception. I vibe-coded this with [gemma-4-26b-a4b](https://lmstudio.ai/models/gemma-4) and [Pi](https://pi.dev/). I might rewrite it by hand someday, but it seems functional for now.

To explore the endpoint and the JSON it returns, you can use:

```
curl --compressed https://xcelenergy.datacapable.com/datacapable/v2/cache/p/xcelenergy/map/events | jq > xcel.json
```
