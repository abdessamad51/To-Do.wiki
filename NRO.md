
### List Nros
For get all Nros:
<p style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;"> GET  api/v1/nros/datatables</p>                

Example response:

<pre style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;">
[
   {
    "id" : "132",
    "name" : "ZOR67"
   }
]
</pre>   
   

### Add Nro
For add Nro :
<p style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;"> POST  api/v1/nros</p>

|Attribute |Type|Required |Description  &nbsp; &nbsp; &nbsp; &nbsp;|
|---------|------|-------|-------|
|token| string|yes| verify authentication|
|name| string|yes| name nro|

Example response:

<pre style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;">
{
   "id":133,
   "name":"df",
   "created_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   },
   "updated_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   }
}
</pre>  

### Update Nro

For update nro :

<p style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;"> PUT api/v1/nros/:id</p>

|Attribute |Type|Required |Description  &nbsp; &nbsp; &nbsp; &nbsp;|
|---------|------|-------|-------|
|id| integer|yes|  The ID for search |
|token| string|yes| verify authentication |
|name| string|yes| name nro|

Example response:

<pre style="background-color: #1c1c35;color:#fff;border-radius: 4px;padding: 10px;">
{
   "id":133,
   "name":"df",
   "created_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   },
   "updated_at":{
      "date":"2023-02-20 15:00:39.000000",
      "timezone_type":3,
      "timezone":"Africa\/Casablanca"
   }
}
