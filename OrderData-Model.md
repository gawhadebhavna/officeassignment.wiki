**OrderHeader**
[
{
"orderId" : "100000",

"orderName" : "Test Order 1" ,

"salesChannelEnumId" : "ScWeb", 

"placedDate" : "2022-04-16 13:27:07.024",

"approvedDate" : "2022-04-16 13:27:07.024",

"statusId" : "ORDER_APPROVED",

"currencyUom" : "USD",

"productStoreId" : "OMS_DEFAULT_STORE",

"grandTotal" : "60.0"
}
]

**Queries to insert**
Order_Header(order_Id,order_Name,sales_Channel_Enum_Id,placed_Date,approved_Date,status_Id,created_By,currency_Uom,product_Store_Id, grand_Total)
values('100000','Test Order 1','ScWeb','2022-04-16 13:27:07.024','2022-04-16 13:27:07.024','10000','ORDER_APPROVED','admin','USD','9000',60.0,60.0)