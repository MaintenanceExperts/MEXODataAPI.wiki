There are a number of common enquiries we get from our customers in term of the tasks they need to integrate from an external application into MEX. Whether it is retrieving data from MEX or writing data to MEX, MEX API gives you the platform to perform these tasks. 

For illustration purposes, we have put together a number of these common queries coded in the MEXODataAPI project.

## Retrieving Data from MEX
OData has a number of functions that allow for whole sets of data to be extracted. These functions allow for these results to be lists to be filtered and returned in the format of your choosing.

### Return the Suppliers in Stores
In this example we query the MEX database to return the full Supplier listing from MEX.

```
static List<vwContactsListing> GetSupplierListing()
{
     List<vwContactsListing> listing = DataToken.vwContactsListings.Where(y => y.ParentContactTypeName == "Supplier").ToList();
     return listing;
}
```
### Retrieve an Assets Details
In this example we query the MEX database to return the Asset’s Details of a particular Asset

```
static Asset GetAssetWithAssetNumber(string assetNumber)
{
      Asset asset = DataToken.Assets.Where(y => y.AssetNumber == assetNumber).FirstOrDefault();
      if (asset == null)
      {
          throw new Exception($"Asset {assetNumber} does not exist");
      }
      return asset;
}
```
## Writing Data To MEX
OData has a number of functions that allow for whole sets of data to be inserted in the MEX database. 

Let's start by creating a new request.

### Creating a Request
#### Parameters
* Request ID
* Is Cancelled
* Is Completed
* Estimated Cost
* Created By
* Created Date
* Modified By
* Modified Date
```
static void CreateRequestWithDescription(string requestDescription)
        {
            // these are the only valid approval statuses
            const string
                pendingApproval = "Pending Approval",
                approved = "Approved",
                declined = "Declined";

            // call GetRequestNumber to retrieve a valid unused request number
            ODataFunctionImportQueryableData requestNumber = DataToken.CreateQuery<ODataFunctionImportQueryableData>("GetRequestNumber").Execute().FirstOrDefault();

            Request newRequest = Request.CreateRequest(
                0, // request ID
                int.Parse(requestNumber.FieldValue), // request number
                false, // is cancelled
                false, // is completed
                0, // estimated cost
                1, // created by
                DateTime.Now, // created date
                1, // modified by
                DateTime.Now, // modified date
                false // is accepted by requester
                );

            newRequest.RequestedByContactID = 1;
            newRequest.RequestDescription = requestDescription;

            // AddToRequests so when SaveChanges is called it gets persisted
            DataToken.AddToRequests(newRequest);
            DataToken.SaveChanges();

            // Requests need a RecordApproval database entry to be valid
            RecordApproval newRequestRecordApproval = RecordApproval.CreateRecordApproval(
                0, // record approval ID
                nameof(Request), // entity Name
                newRequest.RequestID, // request ID
                pendingApproval, // approval status
                1, // approved by
                DateTime.Now, // approved date time
                1, // created by
                DateTime.Now, // created date
                1, // modified by
                DateTime.Now // modified date
                );

            DataToken.AddToRecordApprovals(newRequestRecordApproval);
            DataToken.SaveChanges();
        }
```
### Adding a Reading
Collecting and entering readings is a strenuous task. With WiFi enabled equipment and the right interface, it is possible to insert reading directly into MEX, given the asset reading type exists in the database.
```
static void ProcessReadingForAsset(string assetNumber)
        {
            bool 
                pIsDisregardHoursValidation = true,
                pIsOverwriteOldReading = true,
                pCheckIdentical = true,
                pIsUpdateComponents = false;

            DateTime pCompletedDateTime = DateTime.Now;

            int pFrequencyTypeID = DataToken.FrequencyTypes.Where(y => y.FrequencyTypeName == "Hours").FirstOrDefault().FrequencyTypeID,
                pAssetID = GetAssetWithAssetNumber(assetNumber).AssetID,
                pCreatedContactID = 1,
                pLanguageNameID = 1,
                pNewReading = 5;

            var request = DataToken.CreateQuery<ODataFunctionImportQueryableData>("ProcessReading")
                .AddQueryOption(nameof(pFrequencyTypeID), pFrequencyTypeID)
                .AddQueryOption(nameof(pNewReading), $"'{pNewReading}'")
                .AddQueryOption(nameof(pCompletedDateTime), $"'{pCompletedDateTime.ToString("yyyy-MM-dd hh:mm:ss")}'")
                .AddQueryOption(nameof(pAssetID), pAssetID)
                .AddQueryOption(nameof(pIsUpdateComponents), $"'{pIsUpdateComponents}'")
                .AddQueryOption(nameof(pCreatedContactID), pCreatedContactID)
                .AddQueryOption(nameof(pIsDisregardHoursValidation), $"'{pIsDisregardHoursValidation}'")
                .AddQueryOption(nameof(pIsOverwriteOldReading), $"'{pIsOverwriteOldReading}'")
                .AddQueryOption(nameof(pCheckIdentical), $"'{pCheckIdentical}'")
                .AddQueryOption(nameof(pLanguageNameID), pLanguageNameID);

            ODataFunctionImportQueryableData result = request.Execute().FirstOrDefault();
            Debug.WriteLine(result.FieldValue);
        }
```
### Creating a Work Order
Now let's have a look at creating a brand new Work Order.
#### Essential Parameters
* Work Order ID – New Work Order ID
* Work Order Number - New Work Order Number incremented from last work order number used
* Asset ID – The Asset to be used on the Work Order
* Raised date time
* Work Order Status ID – Status of the Work order
* Created by – User that created the Work Order. In this case Admin 
* Created date time

```
static WorkOrder CreateWorkOrderWithAssetAndWorkOrderDescription(string assetNumber, string workOrderDescription)
        {
            // call the GetWorkOrderDefaults service operation to retrieve a valid unused work order number and default status ID
            List<ODataFunctionImportQueryableData> workOrderDefaults = DataToken.CreateQuery<ODataFunctionImportQueryableData>("GetWorkOrderDefaults").Execute().ToList();
            string
                workOrderNumber = workOrderDefaults[0].FieldValue,
                workOrderStatusID = workOrderDefaults[1].FieldValue;

            Asset workOrderAsset = GetAssetWithAssetNumber(assetNumber);

            // create new entities by using the static Create[Entity] method on each class
            // this will ensure you supply parameters for every field which is not nullable

            WorkOrder newWorkOrder = WorkOrder.CreateWorkOrder(
                0, // work order id
                int.Parse(workOrderNumber), // work order number
                workOrderAsset.AssetID, // asset ID
                false, // is group work order
                DateTime.Now, // raised date time
                false, // is history created 
                0, // overall duration hours
                int.Parse(workOrderStatusID), // work order status ID
                0, // estimated labour cost 
                0, // estimated material cost
                0, // estimated other cost 
                0, // actual labour cost 
                0, // actual material cost 
                0, // actual other cost
                false, // is printed
                0, // progress indicator percentage
                0, // down time hours 
                0, // repair time hours
                false, // is quoted amount invoiced
                1, // created by
                DateTime.Now, // created date time
                1, // modified by
                DateTime.Now, // modified date time
                0, // contractor quote amount
                "Standard", // work order format
                false, // is completed by contractor 
                false, // is contractor work order 
                false, // is contractor invoice paid
                false // is audit
                );

            newWorkOrder.WorkOrderDescription = workOrderDescription;

            DataToken.AddToWorkOrders(newWorkOrder);
            DataToken.SaveChanges();

            Debug.WriteLine($"Work Order Number {newWorkOrder.WorkOrderNumber} was created with Work Order ID {newWorkOrder.WorkOrderID}");

            return newWorkOrder;
        }
```
### Closing a Work Order
```
static void CloseWorkOrderWithWorkOrderNumber(int workOrderNumberToClose)
        {
            WorkOrder workOrderToClose = GetWorkOrderWithWorkOrderNumber(workOrderNumberToClose);

            ODataFunctionImportQueryableData result = DataToken.CreateQuery<ODataFunctionImportQueryableData>("CloseWorkOrdersToHistory")
                .AddQueryOption("pWorkOrderIDs", $"'({workOrderToClose.WorkOrderID})'")
                .AddQueryOption("pCompleteRequests", "'False'").Execute().FirstOrDefault();

            Debug.WriteLine(result.FieldValue);
        }
```
### Creating and Updating a Contact
In this example we will be looking at creating and updating a supplier in MEX
```
static Contact CreateContactWithFirstAndLastName(string firstName, string lastName)
        {
            Contact newContact = Contact.CreateContact(
                0, // contact ID
                firstName, // first name
                true, // is primary contact
                false, // is tax exempt
                0, // customer discount percentage
                0, // catalogue marked up ceiling
                0, // non catalogue marked up ceiling
                0, // catalogue marked up percentage
                0, // non catalogue marked up percentage
                0, // working day hours
                0, // expected freight price
                "Supplier", // contact type
                1, // created by
                DateTime.Now, // created date
                1, // modified by
                DateTime.Now, // modified date
                true, // is active
                DateTime.Now // added date time
                );

            newContact.LastName = lastName;

            DataToken.AddToContacts(newContact);
            DataToken.SaveChanges();

            return newContact;
        }

        static void UpdateContactWithAddress(int contactID, string newAddress)
        {
            Contact contact = DataToken.Contacts.Where(y => y.ContactID == contactID).FirstOrDefault();
            contact.Address1 = newAddress;

            DataToken.SaveChanges();
        }
```