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
Call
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
