# Scope of document
# Business description
## General Remarks regarding the system
1. External Documents (Purchase Orders, Sales Orders) must be confirmed to be ready for business transactions. Once confirmed, they can not be simply deleted. External documents do create corresponding stock moves automatically. Depending on the business needs and workflow, the automatically created moves have to be adapted.
1. Internal Transfers (stock moves between different locations) must always follow the steps:
- Save
- Check Availability
- Validate

## Purchasing Traceability
Purchasing Agents (called Pisteurs) do buy and collect cocoa from farmers (each farmer is assigned to a vendor stock location) based on purchasing agreements. Purchasing agreements define a total quantity to be delivered over a certain period and provide an upfront payment with some discount to the agent. The agreement is fulfilled with multiple deliveries. A delivery is a truckload collected from multiple farmers which will be delivered and unloaded at a particular Caboz Warehouse. Such a delivery contains a traceable lot from each of the farmers visited, weighed at the farm. Each lot has a unique lot number created by an automated sequence. Each delivery (truck load) will be weighed at the Caboz warehouse. The difference between the truck (delivery) weight and the sum of the single lot weights (weighed at the farm) is proportionally adjusted either by adding proportional surplus receipts per lot or by returning lacking weights per lot back to the farmer.

The agent's deliveries are stocked First In First Out (FIFO) at the Caboz warehouse, ready for transportation to the harbor. 
## Internal Transfer from Caboz Warehouse (Location Stock) to the Harbor (Location Output)
## Selling Traceability
# Purchasing Workflow
1. The purchasing agent starts a collection tour and visits farmers. He weighs and collects the harvest from the farmer and either creates a paper receipt or enters the lot quantity and the farmer relation into the Caboz Purchasing Mobile App. When his tour is finished or the truck is fully loaded, he heads to the Caboz Warehouse and unloads. Furtheron we focus on the paper-based workflow, the specifics of the workflow based on the Caboz Purchasing App is described here: [Caboz Purchasing App](https://github.com/twanda/vertical-agriculture/wiki/Mobile-App-for-Purchasing-Agents).

1. Create Purchase Order

![PurchaseOrderPisteurArticles](https://user-images.githubusercontent.com/1814941/133955619-7e871b34-9b83-495a-9d91-69e5a2c550f9.png)

![PurchaseOrderPisteurAutres](https://user-images.githubusercontent.com/1814941/133955620-d30f5af2-c0af-4a52-8cd8-6a4d0a4fec9e.png)

![OperationTypeReceipt](https://user-images.githubusercontent.com/1814941/133955623-c40580c0-b8bf-4611-8cdf-3710b6737533.png)

![PurchaseOrderReadyForReceipt](https://user-images.githubusercontent.com/1814941/133955626-45f251aa-82cc-4970-bc01-d5ce9596311b.png)

1. Create Partial Receipts

A purchase order will be fulfilled by multiple (partial) receipts created using back orders after the first initial receipt. Each receipt is a truck load of lots collected at the farms of the collection tour. Lots are weighed at the farm's site and the true weight might be different to the gauged scales at the Caboz warehouses. For this purpose a weight correction can be made after posting the receipt. The correction will be applied proportionally to all lots in the receipt.
The system creates the first receipts from the purchase order automatically and we have to adapt it.

![FirstPartialReceipt](https://user-images.githubusercontent.com/1814941/133955629-057f7080-1328-422b-a398-8901a9f77a3a.png)


![AdaptingPartialReceipt1](https://user-images.githubusercontent.com/1814941/133955631-b896165b-35e0-453b-aa6d-aed6429347e8.png)


![AdaptingPartialReceipt2](https://user-images.githubusercontent.com/1814941/133955635-93b69fb5-eae9-489a-a060-38f183f8a000.png)

![CreateBackorder](https://user-images.githubusercontent.com/1814941/133955636-a015cb92-6ff1-45d2-8193-2b653372df2f.png)


![ReceiptReadyForWeightCorrection](https://user-images.githubusercontent.com/1814941/133955640-6cd42b04-3600-4fd0-bae1-33da710742f4.png)

![WeightCorrectionDeliveryCreated](https://user-images.githubusercontent.com/1814941/133955643-0a903a95-1345-47fa-bf93-bf9d20be8f68.png)

![WeightCorrectionDetails](https://user-images.githubusercontent.com/1814941/133955649-3e110596-ed68-4490-9f89-dfb59128f882.png)

![WeightCorrectionCheckAvailability](https://user-images.githubusercontent.com/1814941/133955655-3b274da3-080a-4b03-bb08-0b51d4fb7a6c.png)

![WeightCorrectionValidation](https://user-images.githubusercontent.com/1814941/133955661-2ce982dd-2a88-465c-970d-e0fe9a7b9c3a.png)

# Internal Transfer from Caboz Warehouse to Harbor
On request, internal transfers from the Caboz warehouse to the Output location at the harbor have to be posted manually. This is a push operation created by using the operation type "Pick".

![InternalInventoryTransfer](https://user-images.githubusercontent.com/1814941/133956174-a86fcf5c-ceed-4e80-ab62-09c3b71572eb.png)

![InventoryTransferFromStockToHarbor](https://user-images.githubusercontent.com/1814941/133956179-e49f3894-1084-4c0d-b0a8-119c14d5591d.png)

![MarkTransferToBeDone](https://user-images.githubusercontent.com/1814941/133956180-3c1ce897-1def-418e-859a-ce0d1f26923d.png)

![TransferCheckAvailability](https://user-images.githubusercontent.com/1814941/133956186-2195cdbf-ae8d-4046-91cd-a4f899058342.png)