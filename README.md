# Content gap analysis in Python

Compare the entities on a target page with the top entities on the pages Google ranks for a keyword. The Streamlit app flags the entities your page is missing.

Search results come from the [HasData Google SERP API](https://hasdata.com/apis/google-serp-api?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser&utm_content=readme-link), and the same key fetches page content through the [HasData Web Scraping API](https://hasdata.com/apis/web-scraping-api?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser&utm_content=readme-link). Entity analysis needs a Google Cloud Natural Language API key.

[Get an API key](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser&utm_content=readme-link) · [API documentation](https://docs.hasdata.com/apis/google-serp-api/quickstart?utm_source=github&utm_medium=syndication&utm_campaign=content-gap-analyser&utm_content=readme-link)

## Run locally

```bash
python -m pip install -r requirements.txt
python -m streamlit run main.py
```

Enter a page URL, a keyword, your HasData API key and your Google Cloud Natural Language API key in the form, then select **Start Analysis**. The final table shows `Entity`, `Count`, `URLs` and `Missed`.
