
## Running the backend
<b>To run backend follow the below steps:</b> <br/>
```
1. change directory to backend 
2. go build 
3. ./gatorweb 
```

</br>

## Security Enhancement 
* Security enhancement for the project has been done from the backend using JWT. </br>
* Login functionality has been enabled with JWT to authenticate user logins. </br>
* JWT access tokens were generated which are used for authentication while logging in. </br>
* Authorization middleware has been added which sits in between the client and the resource. The middleware would be invoked to validate and authorize the user credentials every time before hitting to the database. </br>
* The mode of access for the APIs created has been changed from public to private so that only authorized users can access the APIs.
</br>
</br>