<h2 align="center">Research on Wikidata</h2>

Wikidata is like a database but includes links between data. For example, you can find "house cat" if your searching keyword is "cat". In "house cat" page, from which data it is inherited, upper classes of it and many other data specific information like life expextancy and heart rate of a cat. These connections are created thanks to Q codes of data and P codes that describe properties which can be "educated at", "color" and likewise. 

***

**Properties**

Properties represent the data value of a declaration. They are like categories. Properties also have labels, description and alias.

|     Label     |      Description        |              Alias            |
| ------------- | ----------------------- | ----------------------------- |
|  Occupation   | occupation of a person  | profession; job; work; career |

To create a property, property proposal is used. It starts with selecting a category for the property that is in mind. Then a form is filled to compleye the proposal.

It should be mentioned that Wikidata does not contain automatic two-directional relationships. If "sky" has color "blue", it should be added that "blue" is color of "sky".

***

**Qualifiers**

Qualifiers are for adding features to values of an item. For example, start time can be a qualifier of "registered historic monument" value of "Eiffel Tower".

***

**Ranks and Sources**

If a statement has more than one value, ranks can be very useful to mention up-to-dateness and correctness of the values. Default rank is called "Normal Rank". To show the current value, "Preferred Rank" is used. For outdated or false information, "Deprecated Rank" is used.

It is also important to show if there is a referenced information in details of a statement. All kinds of sources like books, articles, web pages, reports and likewise can be mentioned in Wikidata. Also, we can link another statement in Wikidata.

***

**Data Types**

Data types tell us about what kind of data that the statement will take. Some of these data types are property, string, item, time, quantity, global coordinates and url.

Global coordinate example:

```wd ac Q520 P625 '{ "latitude": 18.4, "longitude": 226, "precision": 0.016666666666667, "globe": "http://www.wikidata.org/entity/Q111" }'```

***

### How To Connect Wikidata

There are two ways to connect Wikidata. One of them is using its API. Second way is to use Query Service of Wikidata with writing SPARQL.

Example of sending request to Wikidata API in Angular:

_community.service.ts_

```
private wikiUrl = 'https://www.wikidata.org/w/api.php?action=wbsearchentities&limit=50&language=en&format=json&search=';

tagSearch(tag:string): Observable<any> {
    return this.http.get(`${this.wikiUrl}${tag}` + `&origin=*`);
  }
```

_Taking labels and Q codes of the data in community.component.ts_

```
tagSearch(){
    this.arr = this.communityAddForm.get("semanticTag").value.split(" ");
    this.arr.push(this.communityAddForm.get("semanticTag").value);
    for (let tagGroup of this.arr) {
      this.tagArray = null;
      this.communityService.tagSearch(tagGroup).subscribe(data => {
        this.tagArray = data;
        this.suggestionTags = new Array<WikiData>();
        for (let i = 0; i < Object.entries(this.tagArray)[1][1].length; i++) {
          this.suggestionTags[i] = Object.assign({});
          this.suggestionTags[i].label = Object.values(Object.entries(Object.entries(this.tagArray)[1])[1][1][i])[6].toString();
          this.suggestionTags[i].qcode = Object.values(Object.entries(Object.entries(this.tagArray)[1])[1][1][i])[1].toString();
          //this.tags.push(this.suggestionTags[i]);
        }
        this.tags = new Array<WikiData>();
        this.tags.push(this.suggestionTags[0]);
        let tagCount = 0;
        for (let j = 0; j < this.suggestionTags.length; j++) {
          tagCount = 0;
          for(let a = 0; a<this.tags.length; a++){
            if(this.suggestionTags[j].label != this.tags[a].label){
              tagCount = tagCount + 1;
            }
          }
          if (tagCount == this.tags.length) {
            this.tags.push(this.suggestionTags[j]);
          }
        } 

        this.all(this.tags);
        
      }, error => console.log(error));
    }
  }

all(ts: Array<WikiData>){
    let arrayWikiData = new Array<WikiData>();
    arrayWikiData = ts;
    for(let n = 1; n<arrayWikiData.length; n++){
      this.allTags.push(ts[n]);
    }
  }
```

Example of a query from [Wikidata Query Service](https://query.wikidata.org/)

```
#URLs of Wikipedia in all languages
#PREFIX schema: <http://schema.org/>

SELECT ?sitelink
WHERE 
{
  BIND(wd:Q52 AS ?wikipedia)
  ?sitelink schema:about ?wikipedia .
  FILTER REGEX(STR(?sitelink), ".wikipedia.org/wiki/") .
}
```

***

### How to Use Data on Wikimedia Projects

To access data we can use parser function extension which is mentioned in [Extension:ParserFunctions].(https://www.mediawiki.org/wiki/Extension:ParserFunctions)

1. We can access directly: ```{{#statements:part of}}``` or ```{{#statements:P361}}``` will give Earth-Moon system (Q18589965) for Earth.

1. We can access arbitrarily: ```{{#statements:author|from=Q35610}}``` will give Arthur Conan Doyle.

Some statements like industry (P452) may have more than one value.
Values of statements can be texts, images, links and geo-coordinates.

***

**Resources**

* [Wikidata : Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction)
* [Wikidata - Help : Data type](https://www.wikidata.org/wiki/Help:Data_type)
* [Wikidata - Help : Sources](https://www.wikidata.org/wiki/Help:Sources)
* [Wikidata - Help : Qualifiers](https://www.wikidata.org/wiki/Help:Qualifiers)
* [Wikidata - Help : Ranks](https://www.wikidata.org/wiki/Help:Ranks)
* [Wikidata Query Service](https://query.wikidata.org/)
* [How to Use Data on Wikimedia Projects](https://www.wikidata.org/wiki/Wikidata:How_to_use_data_on_Wikimedia_projects)