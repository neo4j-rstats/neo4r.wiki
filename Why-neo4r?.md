## Why on earth another R for Neo4J driver? 

In software engineering, continuity is crucial: a package should not suddenly create a massive amount of breaking changes in a new version, and should ensure as much as possible backward compatibility when a new version is out. 

Backward compatibility is one of the most important thing to ensure that tools are reliable, and ready to be used in production. 

The approach we are taking in {neo4r} provides too many breaking changes and strongly deviates from a previous Neo4J driver {RNeo4J}. In this list, we are trying to provide as much information as possible about the differences between these two packages. 

## 

### Return a list of length consistent with the cypher query 

In {neo4r}, when you're making this query : 

```
query <- 'MATCH (person:Person)-[:ACTED_IN]->(m:Movie)
WITH person, count(*) AS appearances, collect(m.title) AS movies
WHERE appearances > 1
RETURN person.name, appearances, movies'
```
You get a result of length 3, as you asked for three elements. 

```
# neo4r
call_api(query, con)
$person.name
# A tibble: 1 x 1
  value    
  <chr>    
1 Tom Hanks

$appearances
# A tibble: 1 x 1
  value
  <int>
1     2

$movies
# A tibble: 2 x 1
  row         
  <chr>       
1 Forrest Gump
2 Cloud Atlas

# RNeo4J returns
cypher(graph, query)
  person.name appearances                    movies
1   Tom Hanks           2 Forrest Gump, Cloud Atlas
```


### Making the connexion object easy to use and update 

{R6} provides a way to have an easy to manipulate connexion object.

```
> # Test the endpoint
> con$ping()
[1] 200
> # Get Neo4J Version
> con$get_version()
[1] "3.3.3"
> # List constaints (if any)
> con$get_constraints()
# A tibble: 5 x 3
  label    type       property_keys
  <chr>    <chr>      <chr>        
1 hashtags UNIQUENESS name         
2 hashtag  UNIQUENESS name         
3 tweet    UNIQUENESS status_id    
4 user     UNIQUENESS screen_name  
5 source   UNIQUENESS name         
> # Get a vector of labels (if any)
> con$get_labels()
[1] "hashtags" "source"   "tweet"    "user"     "Person"   "Movie"    "hashtag" 
```