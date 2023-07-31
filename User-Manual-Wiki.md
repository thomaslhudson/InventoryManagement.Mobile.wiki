# Inventory Management Mobile

I created Inventory Management Mobile in an effort to learn Xamarin and also demonstrate my current skill set and ability to learn new technology. To keep things simple for the customer I only automated the existing process and did not design a new architecture. It is currently limited to Android. Platform dependent code exists in the iOS project but  has not been tested. The app uses the [Inventory Management Api](https://github.com/thomaslhudson/InventoryManagementAPI) ([https://github.com/thomaslhudson/InventoryManagementAPI]) to communicate with the database.

The app tracks the amount of each beverage in a bar's inventory on a month-to-month basis. The app also provides reporting (custom to the restaurant/bar for which I developed the app).

## Concepts

The following concepts are important to understand before reading or using this app.

###### The Inventory Record

An [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records) is a label used to group data by month and year. Anytime a quantity is entered it is associated with the currently selected Inventory Record. When entering a quantity it is important to confirm the Inventory Record is correct.

###### Running Total

As a beverage can exist in many physical locations (e.g. bar, kitchen, store room) it is important to understand that a running total is kept for each product for a given [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records).

Example: The selected Inventory Record is "Jun / 2023" for this entire example. The product being counted is Pepsi. The quantity at the bar is entered as 53. Then, at a later time the Pepsi in the store room is entered as 38. This 38 will be added to the 53 already counted at the bar and the total for Pepsi will now be 91. Additional quantities entered will be added to this running total. Since the physical location is not recorded it is important keep track of where a beverage has already been entered into the app.

## User Manual

### Settings

The Settings screen is used to set the URL to the Inventory Management Api. This screen will appear the first time you open the app. The URL in the image below is a watermark. Selecting the Save button will save the URL in the app settings and send a test request to the Api. A message will be displayed if the test request fails.

![InvMan-Settings](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/88061ab0-4367-4c0a-b14e-1ccc3f209ffe)



### Home

The Home screen provides 3 option buttons located across the top of the screen and defined below. Each option provides a way to to locate a product for recording inventory for the current [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records). The **Inventory Record** field is used to display and change the current [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records).

- ##### Scan UPC

  Use the device's camera to scan the UPC code on the product label.

![InvMan-Home-ScanUPC](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/1505eb8b-b368-42a8-8ed0-e8902a67bd96)



- ##### Enter UPC

  Manually type the UPC code from the product label. Selecting the **Enter UPC:** field will display the soft keyboard. 

![InvMan-Home-EnterUPC](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/570e0fd9-2769-42b2-bbcc-bfa5051d0eb7)




- ##### Select Product

  Select the product from a list of all active products. Tap the product name to open the [Inventory Item](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-item-detail) screen and to record a quantity.

  The list can also be filtered by typing text (or any portion thereof) into the field to the right of the magnifying glass icon. The list is filtered as you type and will include only those products with a name containing the filter text. As an example and using the image below, typing "stills" will result in a list of only products with a name containing "stills" (3 products from the list in the image). Removing the filter text will restore the list to reflect all products. The filter is case-insensitive.
  
![InvMan-Home-SelectProduct](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/c39f763d-e53f-4840-84fa-7f35984d7bdf)



#### Inventory Item Detail

This screen is displayed for a specific product and includes the following:

- Currently selected [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records). 

  This field will appear with a light green background if this is the first quantity entered for the given Inventory Record for this product.

  This field will appear with a light blue background if an amount already exists for this product and the displayed Inventory Record (Month/Year). The  [Running Total](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#running-total) will be displayed in the History section at the bottom of this screen along with totals from past Inventory Records for the product.

- Product Name field

- Product Group field

- Add Quantity field

  This is where the current quantity of the product is entered. The quantity refers to the number of units (or fraction of a unit) at the current physical  location.

  As the same product may exist in multiple physical locations (bar, store room, kitchen, etc.) any previously entered quantity will be displayed as a [Running Total](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#running-total) in the History section at the bottom of the screen.

- Save button

  Selecting this button creates a new [Running Total](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#running-total) (or adds to an existing one) for the product and selected Inventory Record.

- Edit Product button

  Selecting this button displays the Product Details screen where details about the product can be viewed or changed

- Cancel button

  Discards any unsaved changes and activates the previous screen.

- History
  
  This appears when a current running total exists for the current Inventory Record and/or if there are existing totals for other Inventory Records. In the example below, the History section in the image on the left reflects no quantity has been added yet for June / 2023 for Fort Point KSA. The image on the right reflects a  running total for the same product (Fort Point KSA). Both images reflect totals for past Inventory Records.
  
  
  | First Quantity For June / 2023                               | Subsequent Quantity for June / 2023                          |
  | ------------------------------------------------------------ | ------------------------------------------------------------ |
  |![InvMan-Home-ItemDetail-New](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/9ac5e4d3-6ac7-4960-adeb-e554cfd695a1) |![InvMan-Home-ItemDetail-Subsequent](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/7535b8d4-9174-498e-b64e-6765e38de82d) |
  
  

### Inventory Records

This screen provides a list of existing [Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#inventory-records) and an Add button in the top right for corner for creating new Inventory Records (see [Add Inventory Record](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#add-inventory-record)).

![InvMan-Menu-InventoryRecords](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/341844ea-00d9-4445-b11d-260a22b87440)

#### Add Inventory Record

Select the Add button to create a new Inventory Record. Select a Month. Select a Year. Select the Create button. Currently the label name of an Inventory Record is limited to a month name and a year.

![InvMan-Menu-InventoryRecords-Add](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/29e0983d-c73d-4c75-b0c3-168a696cde70)

### Products

The Products screen displays a list of products that exist in the database. It also contains an Add button in the top right corner for adding new products to the database (see [Add New Product](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#add-new-product)). 

There are 3 filters that can be used individually or together to shorten the list and help find a product. The list is updated immediately based on all filters being used. 

- Filter Text

  Typing text in the field to the right of the magnifying glass will immediately update the list of products to display only those products whose name contains the text (see image below labeled "With Filter Text").

- By Group

  Each product is assigned to a Group (see [Groups](https://github.com/thomaslhudson/InventoryManagement.Mobile/wiki/User-Manual-Wiki#groups)). Use the "Show Filters" to display the list of Groups. Selecting a group will immediately update the list to include only products assigned to the selected Group. 

- Active Status

  The list initially displays all products with a status of "Active". This can be changed to display all products with a status of "Inactive". Selecting the "All" option will display all products regardless of status.

The list can also be searched by typing text (or any portion thereof) into the field to the right of the magnifying glass icon. The search text is case-insensitive. The list is updated as you type and will include only those products with a name containing the search text (see Filtered image below). Removing the filter text will restore the list to reflect all products.

This list can also be filtered by active status to include all products (active and inactive). Tap the "Show Filter" to display the filter options. Selecting a filter option (Active, Inactive, or All) will immediately update the list to include only products that match the selected filter.

| No Filters (Default)                                         | With Filter Text ("tequila")                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
|![InvMan-Menu-Products](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/9bc8e98d-dc52-48cf-96fa-6e2539dda76e)|![InvMan-Menu-Products-Filtered-By-Text](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/0d339b57-a162-4241-a475-d981a863c243)|

| Filter By "Group Name" (Kitchen Wine)                        | Filter By "Group Name" AND "Inactive" Status                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
|![InvMan-Menu-Products-Filtered-By-Group-Name](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/00e532f7-fed6-49d8-b960-04e3faa5c365)|![InvMan-Menu-Products-Filtered-By-Inactive-Statuspng](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/28e84be3-0898-4b27-b8ca-e3716f9a2f5f)|

To "reset" the filters:

1. If the "Show Filters" down arrow is visible, select it to display the filters.
2. Remove any search text, if not  "Show All Groups" and select the "Active" option.
3. Select "Show All Groups".
4. Select the "Active" option.

#### Select A Product

Select a product from the list to view or update the product details. The Save button will become available once a change is made. Make any necessary changes to any of the fields and select the Save button or the Cancel button to return to the [Products](#Products) list.

![InvMan-ProductDetail](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/8835892e-b10d-4222-93fc-e746ccb30509)


#### Add New Product

Use this screen to add a new product to the database.

- Name

  Enter the name of the product. You will be notified if a product with the same name already exists in the database. This can happen when dealing with different sizes of the same product. This can be addressed by adding the size to the product name (instead of "Maker's Mark" enter "Maker's Mark 1.75L", "Maker's Mark 375ml", etc.).

- UPC

  Enter the 12 digit UPC number from the product label. You will be notified if a product with that UPC number already exits in the database.

- Unit Price

  Enter the cost of the item. This is a decimal field, but only necessary digits are required (i.e. enter 15 for 15.00, 25.5 for 25.50).

- Active

  Ticking this checkbox will allow the product to be included in taking inventory. Leaving it empty will add the product to the database but it will not appear in lists of products that can be counted when taking inventory.

- Group

  Select a Group from the list list of Group Names. See the bar manager is you are not sure which Group to select

- Save

  Select the Save button to save a new product record to the database.

![InvMan-ProductAdd](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/e09434e2-4c3f-477f-818f-ef2a9fc5b904)

### Groups

The Groups screen displays a list of all of the Group Names. These are labels that will be associated with a product for reporting purposes. To

Tap on a name to update the name.

Select "Add" in the upper right corner to create a new Group Name in the database.

### Reports

The Reports screen provides access to 2 custom reports.

#### Group Totals by Record

This report displays Group Totals by Inventory Record.

Select this report and then select an Inventory Record.

![InvMan-Reports-GroupTotalsByRecord](https://github.com/thomaslhudson/InventoryManagement.Mobile/assets/35583015/00b97482-b9c1-405a-96eb-a0464bf28f35)

... Word in progress - to be continued ...