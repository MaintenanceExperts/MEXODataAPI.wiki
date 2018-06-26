If you do have the MEX Security Turned on then accessing your data through OData will require you to set up the Basic Authentication in the OData header. The Basic Authorisation’s makeup in the header will look like this: _basic + user name + ‘:’ + Password base 64 converted_. Here is an example of an authentication header using the admin user **Authorization: Basic QWRtaW46QWRtaW4=**

In our project, a username and password must be predefined and we recommend that the credentials used are that of an admin user. Going forward the project will reference these details for the initialisation of the authentication token and the encryption to be used:

```
const string
MEXUsername = "admin",
MEXPassword = "admin",
MEXURL = "https://trial.mex.com.au/MEXAPI/OData.svc"; // change this URL to your own MEX server, or you can use the API trial link for testing

static MEXEntities DataToken { get; set; }
.
.
.
private static void DataToken_BuildingRequest(object sender, System.Data.Services.Client.BuildingRequestEventArgs e)
{
    // authenticate your request with MEX login credentials

    string auth = Convert.ToBase64String(
        Encoding.UTF8.GetBytes($"{MEXUsername}:{MEXPassword}")
    );

    e.Headers.Add("Authorization", $"Basic {auth}");
}
```