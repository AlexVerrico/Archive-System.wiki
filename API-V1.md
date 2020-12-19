All requests to the API must be authorised.  
You must include the `uid` (user id) and `auth` keys in your request body to accomplish this.  
The default base url for this api is `/api/v1`  
<br/>

### /seek/by_id (GET)
Returns the entry that has the exact same id as what is submitted  
**Parameters:**  
 - id: ID of the entry to retrieve.  

**Returns:**  
JSON dictionary containing the keys `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  
Eg.
```
{
  "id": "000008",
  "location": "location1",
  "name": "name12",
  "origin": "origin1",
  "path": "path12",
  "retrieval_date": "retrieval_date1",
  "tags": "tag1,tag2"
}
```


### /seek/by_name (GET)
Searches for any entries who's name contains the value submitted
**Parameters:**  
 - name: the name to search for

**Returns:**  
If there's no results, it will return a JSON dictionary in the following format: `{'name': _name, 'id': "no_results"}` where `_name` is the name that you submitted.  
If there is results, it will return a JSON list of dictionaries containing the keys `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  
Eg. 
```
[
  {
    "id": "000001",
    "location": "location1",
    "name": "name12",
    "origin": "origin1",
    "path": "path12",
    "retrieval_date": "retrieval_date1",
    "tags": "tag1,tag2"
  },
  {
    "id": "000002",
    "location": "location1",
    "name": "name12",
    "origin": "origin1",
    "path": "path12",
    "retrieval_date": "retrieval_date1",
    "tags": "tag1,tag2"
  }
]
```


### /seek/by_tag (GET)
Searches for any entries who's tag(s) contain the value submitted
**Parameters:**  
 - tag: the tag to search for. Note that submitting the value "tor" will match any results with the tag "vic***tor***ia" as it contains "tor".

**Returns:**  
If there's no results, it will return a JSON dictionary in the following format: `{'tag': _tag, 'id': "no_results"}` where `_tag` is the tag that you submitted.  
If there is results, it will return a JSON list of dictionaries containing the keys `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  
Eg. 
```
[
  {
    "id": "000001",
    "location": "location1",
    "name": "name12",
    "origin": "origin1",
    "path": "path12",
    "retrieval_date": "retrieval_date1",
    "tags": "tag1,tag2"
  },
  {
    "id": "000002",
    "location": "location1",
    "name": "name12",
    "origin": "origin1",
    "path": "path12",
    "retrieval_date": "retrieval_date1",
    "tags": "tag1,tag2"
  }
]
```


### /update/by_id (POST)
Updates the entry that has the exact same id
**parameters**:  
 - id: ID of the entry to update
 - data: a dictionary containing the following keys: `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  
**returns**:  
Nothing.  