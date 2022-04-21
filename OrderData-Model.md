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
insert into Order_Header(order_Id,order_Name,sales_Channel_Enum_Id,placed_Date,approved_Date,status_Id,created_By,
currency_Uom,product_Store_Id, grand_Total)
values('100000','Test Order 1','ScWeb','2022-04-16 13:27:07.024','2022-04-16 13:27:07.024','10000','ORDER_APPROVED','admin','USD','9000',60.0,60.0)

**OrderItem**

[
{
"orderId" : "100000",

"orderItemSeqId" : "00001",

"orderItemTypeId" : "PRODUCT_ORDER_ITEM",

"productId" : "WG-1111",

"quantity" : "15.0",

"unitPrice" : "59.99",

"itemDescription" : "Micro Chrome Widget",

"statusId" : "ORDER_APPROVED"
}
]

**Query to insert**
insert into Order_Item(order_Id,order_Item_Seq_Id,order_Item_Type_Id,product_Id,quantity,unit_Price,item_Description,status_Id)
values('100000','00001','PRODUCT_ORDER_ITEM','WG-1111',15.0,59.99,'Micro Chrome Widget','ORDER_APPROVED')


**PaymentMethod**

[
{
 "paymentMethodId" : "Test Order 1 Cc",

 "paymentMethodTypeId" : "CREDIT_CARD",

 "partyId" : "01bhavna",

 "fromDate" : "2022-04-16 00:00:00.000"

 }
]

**Query to insert**
insert into Payment_Method(payment_Method_Id,payment_Method_Type_Id,party_Id,from_Date)values('Test Order 1 Cc','CREDIT_CARD','01bhavna','2022-04-16 00:00:00.000')


**CreditCard**

[
{
"paymentMethodId" : "Test Order 1 Cc",

"cardType" : "CCT_VISA",

"cardNumber" : "4242424242424242",

"expireDate" : "02/25",

"firstNameOnCard" : "bhavna",

"lastNameOnCard" : "gawhade",
}
]

**Query to insert**
insert into Credit_Card(payment_Method_Id,card_Type,card_Number,expire_Date,first_Name_On_Card,last_Name_On_Card)
values('Test Order 1 Cc','CCT_VISA','4242424242424242','02/25','bhavna','gawhade')


**PaymentGatewayResponse**

[
{
"paymentGatewayResponseId" : "2222",

"orderPaymentPreferenceId" : "2022",

"altReference" : "1250501206422",

"amount" : "60.0",

"currencyUomId" : "USD",

"gatewayCode" : "100",

"gatewayFlag" : "A",

"gatewayMessage": "This is a test processor; no payments were captured or authorized.",

"paymentMethodId" : "Test Order 1 Cc",

"paymentMethodTypeId" : "CREDIT_CARD",

"paymentServiceTypeEnumId" : "PRDS_PAY_AUTH",

"referenceNum" : "1250501206422",

"transCodeEnumId" : "PGT_AUTHORIZE",

"transactionDate" : "2022-04-16 14:56:46.498"

}
]

**Query to insert**

insert into Payment_Gateway_Response(payment_Gateway_Response_Id,order_Payment_Preference_Id,alt_Reference,amount,currency_Uom_Id,gateway_Code,gateway_Flag,gateway_Message,payment_Method_Id,
payment_Method_Type_Id,payment_Service_Type_Enum_Id,reference_Num,trans_Code_Enum_Id,transaction_Date)
values('2222','2022','1250501206422',60,'USD','100','A','This is a test processor; no payments were captured or authorized.','22','CREDIT_CARD','PRDS_PAY_AUTH','1250501206422','PGT_AUTHORIZE','2022-04-16 14:56:46.498')


**Shipment**

[
{
 "shipmentId" : "2222",

 "shipmentTypeId" : "SALES_SHIPMENT",

 "statusId" : "SHIPMENT_INPUT",

 "primaryOrderId" : "SHUBHAM2022",

 "primaryShipGroupSeqId" : "00001",

 "estimatedShipCost" : "12.45",

 "originFacilityId" : "WebStoreWarehouse",

 "originContactMechId" : "CURRENT2022",

 "originTelecomNumberId" : "PHONE2022",

 "destinationContactMechId" : "CURRENT2022",

 "destinationTelecomNumberId" : "PHONE2022",

 "partyIdTo" : "01bhavna",

 "createdDate" : "2022-04-18 12:59:26.8"
 }
 ]

**Query to insert**

insert into Shipment(shipment_Id,shipment_Type_Id,status_Id,primary_Order_Id,primary_Ship_Group_Seq_Id,estimated_Ship_Cost,origin_Facility_Id,origin_Contact_Mech_Id,origin_Telecom_Number_Id,
destination_Contact_Mech_Id,destination_Telecom_Number_Id,party_Id_To,created_Date)
values('2222','SALES_SHIPMENT','SHIPMENT_INPUT','SHUBHAM2022','00001',12.45,'WebStoreWarehouse','CURRENT2022','PHONE2022','CURRENT2022','PHONE2022','SHUBHAM1004','2022-04-18 12:59:26.8')