Welcome to the time-attendence wiki!<br>
REST API Reference:<br>
{node} = "logs" or "users"<br>
<h4>Get list of users or logs:</h4>
<dl><dd>GET : http://ip-address:5000/classes/{node}</dd></dl>
<h4>Get a users or logs by row-id (self created string):</h4>
<dl><dd>GET : http://ip-address:5000/classes/{node}/{row-id}</dd></dl>
<h4>Create new log or user:</h4>
<dl><dd>POST : http://ip-address:5000/classes/{node} , json request format : {String : String or int}</dd></dl>
<h4>Edit log or user by row-id (self created string):</h4>
<dl><dd>PUT : http://ip-address:5000/classes/{node}/{row-id} , json request format : {String : String or int}</dd></dl>
<h4>Delete a user or log:</h4>
<dl><dd>DELETE : http://ip-address:5000/classes/{node}/{row-id}</dd></dl>
<h4>Import Logs:</h4>
<dl><dd>GET : http://ip-address:5000/classes/logs/{mode}</dd>
<dd>{mode} = "all" , all logs</dd>
<dd>{mode} = "new" , only new logs (never downloaded)</dd></dl>
<h4>Dump operatios:</h4>
edit multiple entry by row-id<br>
<dl><dd>POST : http://ip-address:5000/classes/{node}/dump/{mode} ,json request format : {"ids" : Array[String]}</dd>
<dd>{mode} = "delete" , delete all entry</dd>
<dd>{mode} = "edit" , flag as downloaded every log matching passed row-id, {node} must be "logs"</dd></dl>