This shows from which website people come to the item (a collection, project, or individual article).

Copy the article_ID/collection_ID.

In Postman, post a GET request like this:

`https://stats.figshare.com/ices-library/top/views/article?item_id=19772374&count=10&sub_item=referral`

By default it counts referrals from the first of the current month, for referrals since publication add `&start_date=2022-11-03`, for example.

Click send, and the response is available as a JSON.

`{
    "top": {
        "www.ices.dk": 766,
        "ices-library.figshare.com": 417,
        "www.google.com": 253,
        "t.co": 218,
        "eventdata.crossref.org": 135,
        "theconversation.com": 43,
        "doi.org": 36,
        "www.fishsec.org": 30,
        "thefishingdaily.com": 29,
        "intranet.wur.nl": 17
    }
}`