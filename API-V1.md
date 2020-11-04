All requests to the API must be authorised.  
You must include the `uid` (user id) and `auth` keys in your request body to accomplish this.  
The default base url for this api is `/api/v1`  
<br/>
### /seek/by_id (GET)
**Parameters:**  
 - id: ID of the entry to retrieve.  

**Returns:**  
JSON dictionary containing the keys `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  

### /update/by_id (POST)
**parameters**:  
 - id: ID of the entry to update
 - data: a dictionary containing the following keys: `id`, `name`, `origin`, `retrieval_date`, `location`, `path`, and `tags`  
**returns**:  
Nothing.  