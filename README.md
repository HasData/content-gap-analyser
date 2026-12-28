# Content Gap Analyser

A Streamlit app that shows which topics the top Google results for a keyword cover and your page does not. The search data comes from the [Google SERP API](https://hasdata.com/apis/google-serp-api?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser) from HasData.

[Get an API key](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser) | [API documentation](https://docs.hasdata.com/apis/google-serp/serp?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser)

## What it does

1. Gets the organic results for your keyword.
2. Loads each page and extracts its text.
3. Finds the entities on each page with the Google Cloud Natural Language API.
4. Does the same for your page and highlights the entities it misses.

## Run it

You need a HasData API key and a Google Cloud API key with the Natural Language API turned on. Enter both in the form.

```bash
pip install -r requirements.txt
streamlit run main.py
```
