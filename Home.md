#### Creating Account and Obtaining aut Token
1. Signup for free account @ https://ngrok.com/
2. Login : https://dashboard.ngrok.com/login
3. Navigate to following url https://dashboard.ngrok.com/auth   and copy the auth token

#### Exposing Local IP to External world 
1. Login to machine
2. Download appropriate ngRock binary version and unzip it
```
$ unzip /path/to/ngrok.zip
```
3. Run ngRock with ngrock auth token as an arugument
```
./ngrok authtoken <AUTH_TOKEN>
```

4. To view ngRock Help
```
./ngrok help
```
5. To expose port 8080 use following command
```
./ngrok http 8080
```
![ngrockoutput](https://github.com/rajendrapenumalli/NgRock/blob/master/ngrockOutput.png)

* Refer : https://ngrok.com/download


References:
* Signup Link For Free ngRock Account: https://dashboard.ngrok.com/signup
* http://diegocarrasco.com/how-to-create-a-ssh-tunnel-with-ngrok-on-ubuntu-server-aka-ssh-access-to-your-local-server-in-local-network-with-dynamic-ip/
