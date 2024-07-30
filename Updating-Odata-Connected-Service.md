The MEX entities are generated through the use of a OData Connected Service, this will generate a DataServiceContext based on the service found in the provided endpoint URL. Please note, in later versions of Visual Studio the Odata Connected Service tool is no longer integrated, and now requires the installation of the Odata Connected Service Extension.

`"ExtendedData": {
  "ServiceName": "MEXOData",
  "Endpoint": "https://trial.mex.com.au/MEX/OData.svc/$metadata"
 }`

Set the Endpoint value, located in **MEXOdataAPI > Connected Services > ConnectedService.json**, to the URL of your MEX Application followed by /Odata.svc/$metadata. The context can then be updated through the Solution Explorer:

![image](https://github.com/user-attachments/assets/477a518e-7c57-499e-9e4d-b3b058da00d9)

This process will re-generate the **MEXODataReference.cs** file.