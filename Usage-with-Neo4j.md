Neo4j is incredibly flexible and easy to use. It's a good tool to prototype with because new features are easy to implement. 

### Schema

Toomba creates `Concept`, `Keyword`, `Entity`, `Taxonomy`, `CIConcept` (ConceptInsights Concept), and `REMention` nodes that connect to your input node, which is defined by `MATCH (n:nodeType {id: nodeId})`. The edges are labeled `HAS_CONCEPT`, `HAS_KEYWORD` etc, and all have `score` properties. `HAS_KEYWORD` and `HAS_ENTITY` also have `sentiment` properties, which ranges from [-1, 1]. `Concept`, `Keyword` and `Entity` nodes are connected to `Type` nodes through an `IS_A` relationship, which continues as `Type` nodes connect to other `Type` nodes. `Taxonomy` has its own chain of `IS_A` relationships, but they connect to other `Taxonomy` nodes, as does `CIConcept`. 

Nothing is required to set beforehand since you don't need to predefine any types in neo. We recommend setting indexes and unique constraints on all of the toomba types on the `id` field to prevent duplicates and increase toombatization speed (most of the transactions are `MERGE` statements). 

![schema](https://github.ibm.com/watson-prototypes/toomba/blob/master/pictures/schema.png)

### Ingestion

At a high level, you make a post request to the toomba service with `{ nodeType, nodeId, content, contentType }` json-encoded in the post-body, and get a result in the form `{ message: '', status: 'OK | ERROR', transactions: []}`. The transactions will be an array of insert statements that you execute on your neo4j database. An example in python:

```python
# using py2neo driver
graph = Graph()

# first, you need to create the node. The transactions returned by toomba assume that a node with this
# type and this id exists already, and will attach concepts, entities, keywords, and taxonomies to this node.
graph.cypher.execute('MERGE (n:test {id: "Barack Obama"})')

# only need to supply nodeType, nodeId, and content. contentType is text by default
# contentType URL and HTML are also supported.
rsp = requests.post("http://toomba.mybluemix.net/cypher/roombamatize", json={
    "nodeType": "test",
    "nodeId": "Barack Obama",
    "content": "Barack Obama is the president of the united states.",
    "contentType": "text",
    "annotators": { "alchemy": { "apikey": "" }, "relationship-extraction": { "username": "", "password": "" } }
})

# response is given as a json object with fields 'status' 'message' and 'transactions' which is an array of transactions.
parsed = rsp.json()

# loop through transactions and execute them against the db.
for transaction in parsed['transactions']:
  graph.cypher.execute(transaction)

# for some performance gains can do:
tx = graph.cypher.begin()
for transaction in parsed['transactions']:
    tx.append(transaction)
tx.commit()
# the risk of this is if one of the statements fails, then none of them will end up executed on the db. Typically, you don't want this behaviour - it's not the end of the world if you don't attach a concept to a node.


print("done")
```

### Similarity

Toomba links your documents together through 'concepts', which come from a variety of Watson services. This enables you to implement advanced NLP-enabled comparator functions relatively easily. One of the more common comparators we've implemented is text-to-text similarity.

Given an input node thats been toombatized, `MATCH (d:docType {id: docId})` we want to find other similar documents of the same type. A simple way to do this is to run: 
```cypher
MATCH (d:docType {id: docId})-[r1:HAS_CONCEPT|:HAS_ENTITY|:HAS_KEYWORD|:HAS_CIConcept|:HAS_REMention|:HAS_TAXONOMY]->(c)<-[r2]-(target:docType)
return target, COLLECT([r1, c, r2]) as evidence, COUNT(c) as occurrences
ORDER BY occurrences DESC
LIMIT 50
```

This will return rows of `docType`, an array of `edge - concept - edge` tuples, and a count of the number of shared concepts, ranked by the amount of shared concepts. The next step here might be to re-rank these based on actual properties of the individual connections between your input document, the concept, and the target document. A naive implementation might be

```python
result = []
for row in rows:
  score = 0
  for triple in evidence:
    score += .5 * triple[0]['score'] + .5 * triple[2]['score']
  result.append({
    'doc': row['target'].properties,
    'score': score
  })

return sorted(result, lambda o: -r['score'])[:limit]
```

This algorithm is a decent starting point. There are tons of other factors that you would probably want to take into account for your specific use - the frequency of a concept is a useful variable, and using the sentiment property on the edges is also interesting. 