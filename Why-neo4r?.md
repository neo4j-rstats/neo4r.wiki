## Why on earth another R for Neo4J driver? 

In software engineering, continuity is crucial: a package should not suddenly create a massive amount of breaking changes in a new version, and should ensure as much as possible backward compatibility when a new version is out. 

Backward compatibility is one of the most important thing to ensure that tools are reliable, and ready to be used in production. 

The approach we are taking in {neo4r} provides too many breaking changes and strongly deviates from a previous Neo4J driver {RNeo4J}. In this list, we are trying to provide as much information as possible about the differences between these two packages. 

## What makes the diff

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

### Returning graph objects 

{neo4r} relies on the up to date API endpoint, and returns graph objects when asked for: 

```
'MATCH p=()-[r:MAINTAINS]->() RETURN p LIMIT 5' %>%
  call_api(con, type = "graph")
#> $nodes
#> # A tibble: 9 x 3
#>   id    label     properties
#>   <chr> <list>    <list>    
#> 1 0     <chr [1]> <list [5]>
#> 2 1     <chr [1]> <list [1]>
#> 3 2     <chr [1]> <list [5]>
#> 4 3     <chr [1]> <list [1]>
#> 5 4     <chr [1]> <list [5]>
#> 6 5     <chr [1]> <list [1]>
#> 7 6     <chr [1]> <list [5]>
#> 8 7     <chr [1]> <list [1]>
#> 9 8     <chr [1]> <list [5]>
#> 
#> $relationships
#> # A tibble: 5 x 5
#>   id    type      startNode endNode properties
#>   <chr> <chr>     <chr>     <chr>   <list>    
#> 1 0     MAINTAINS 1         0       <list [0]>
#> 2 1     MAINTAINS 3         2       <list [0]>
#> 3 2     MAINTAINS 5         4       <list [0]>
#> 4 3     MAINTAINS 7         6       <list [0]>
#> 5 4     MAINTAINS 5         8       <list [0]>
#> 
#> attr(,"class")
#> [1] "neo"  "list"
```

### Implenting a pipe-friendly approach

You can write your query as such : 

```
'MATCH p=()-[r:MAINTAINS]->() RETURN p' %>%
  call_api(con, type = "graph") %>%
  extract_nodes() %>%
  unnest_nodes() %>%
  dplyr::filter(label == "Maintainer") %>%
  dplyr::count(name)

# A tibble: 91 x 2
   name                            n
   <chr>                       <int>
 1 abdulmonem alsaleh              1
 2 abhilash gangadharan            1
 3 adam j. rothman                 1
 4 alexander sohn                  1
 5 alexander yermanos              1
 6 andrea benedetti                1
 7 andreas diomedes soteriades     1
 8 andreas kiermeier               1
 9 andreas scheidegger             1
10 andrey a shabalin               1
# ... with 81 more rows
```

### Thinking 'R-first'

{neo4r} is designed to be "already familiar" to R user — i.e., the package was thought to be seamlessly integrated in your R data science worflow, here are some examples : 

+ the pipe we've seen above

+ Easy to combine with dplyr/tidyr and ggplot2 

+ Results are parsed to dataframe or/and list-columns dataframes: the "heavy lifting" for parsing the API results is done by the package, not by the end user. That way, you can focus on data manipulation instead of creating your own tool to parse the results. 

+ `as_nodes` and `as_relationships` allow to send R object directly to Neo4J : 

// Coming soon

+ you can work with several other packages like {igraph}, {ggraph}, {tidygraph}...

For example, you can natively turn the results to an igraph object : 

```
'MATCH p=()-[r:MAINTAINS]->() RETURN p LIMIT 5' %>%
  call_api(con, type = "graph") %>% 
  convert_to("igraph") %>%
  plot()
```

Or with `{ggraph}` : 

```
library(ggraph)
'MATCH p=()-[r:MAINTAINS]->() RETURN p LIMIT 10' %>%
  call_api(con, type = "graph") %>% 
  convert_to("igraph") %>%
  ggraph() + 
  geom_node_label(aes(label = name, color = group)) +
  geom_edge_link() + 
  theme_graph()
```

### Making the connexion object easy to use and update 

{R6} provides a way to have an easy to manipulate connexion object.

```
con <- neo4j_api$new(url = "http://localhost:7474", 
                     user = "neo4j", password = "pouetpouet")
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

### Read and send cypher 

`read_cypher` reads a cypher file and returns a tibble of all the calls contained in the file

```{r}
read_cypher("data-raw/create.cypher")
```

`send_cypher` reads a cypher file, and send it the the API. By default, the stats are returned. 

```{r eval = FALSE}
send_cypher("data-raw/constraints.cypher", con)
```

`load_csv` functions sends csv from an url to the Neo4J browser. 