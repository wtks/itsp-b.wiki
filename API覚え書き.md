## [Semantic Scholar API](http://s2-public-api-prod.us-west-2.elasticbeanstalk.com)

## [dblp search API](https://dblp.uni-trier.de/faq/13501473)
キーワード検索できる

使用例
https://dblp.org/search/publ/api?format=json&c=0&h=5&q=covid

```javascript
title = response.hits.hit[n].info.title
doi = response.hits.hit[n].info.doi // can be undefined
```