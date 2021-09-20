# Scope of document
# Business description
## Purchasing Traceability
Purchasing Agents (called Pisteurs) do buy and collect cocoa from farmers (each farmer is assigned to a vendor stock location) based on purchasing agreements. Purchasing agreements define a total quantity to be delivered over a certain period and provide an upfront payment with some discount to the agent. The agreement is fulfilled with multiple deliveries. A delivery is a truckload collected from multiple farmers which will be delivered and unloaded at a particular Caboz Warehouse. Such a delivery contains a traceable lot from each of the farmers visited, weighed at the farm. Each lot has a unique lot number created by an automated sequence. Each delivery (truck load) will be weighed at the Caboz warehouse. The difference between the truck (delivery) weight and the sum of the single lot weights (weighed at the farm) is proportionally adjusted either by adding proportional surplus receipts per lot or by returning lacking weights per lot back to the farmer.

The agent's deliveries are stocked First In First Out (FIFO) at the Caboz warehouse, ready for sale.
## Internal Transfer from Caboz Warehouse (Location Stock) to the Harbor (Location Output)
## Selling Traceability
# Purchasing Workflow
1. The purchasing agent starts a collection tour and visits farmers. He weighs and collects the harvest from the farmer and either creates a paper receipt or enters the lot quantity and the farmer relation into the Caboz Purchasing Mobile App. When his tour is finished or the truck is fully loaded, he heads to the Caboz Warehouse and unloads. Furtheron we focus on the paper-based workflow, the specifics of the workflow based on the Caboz Purchasing App is described here: [Caboz Purchasing App](https://github.com/twanda/vertical-agriculture/wiki/Mobile-App-for-Purchasing-Agents).

1. Create Purchase Order

/file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/PurchaseOrderPisteurArticles.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/PurchaseOrderPisteurAutres.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/OperationTypeReceipt.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/PurchaseOrderPisteur.png

1. Create Partial Receipts

A purchase order will be fulfilled by multiple (partial) receipts created using back orders after the first initial receipt. Each receipt is a truck load of lots collected at the farms of the collection tour. Lots are weighed at the farm's site and the true weight might be different to the gauged scales at the Caboz warehouses. For this purpose a weight correction can be made after posting the receipt. The correction will be applied proportionally to all lots in the receipt.


file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/PartialReceipt.png


file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/AdaptingPartialReceipt1.png


file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/AdaptingPartialReceipt2.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/CreateBackorder.png


file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/FinishedReceipt.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/WeightCorrectionDelivery.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/WeightCorrectionDetails.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/WeightCorrectionCheckAvailability.png

file:///home/ermin/Documents/twanda/twanda/02_MarketingSales/Customers/Caboz/WorkflowScreenshots/WeightCorrectionValidation.png

# Internal Transfer from Caboz Warehouse to Harbor
On request, internal transfers from the Caboz warehouse to the Output location at the harbor have to be posted manually. This is a push operation created by using the operation type "Pick".

![InternalInventoryTransfer](https://user-images.githubusercontent.com/1814941/133956174-a86fcf5c-ceed-4e80-ab62-09c3b71572eb.png)

![InventoryTransferFromStockToHarbor](https://user-images.githubusercontent.com/1814941/133956179-e49f3894-1084-4c0d-b0a8-119c14d5591d.png)

![MarkTransferToBeDone](https://user-images.githubusercontent.com/1814941/133956180-3c1ce897-1def-418e-859a-ce0d1f26923d.png)

![TransferCheckAvailability](https://user-images.githubusercontent.com/1814941/133956186-2195cdbf-ae8d-4046-91cd-a4f899058342.png)