### Here we are understanding all about the Order Data model.
The ORDER entity is subtyped into SALES ORDER and
PURCHASE ORDER to cover both sales and purchase orders. Orders are com-
posed of ORDER ITEMs that specify the product(s) that are to be ordered,
hence the relationship to PRODUCT. The ORDER ITEM is also subtyped into
PURCHASE ORDER ITEM and SALES ORDER ITEM to accommodate information about the ORDER ITEM that is just for a purchase order item or for a
sales order item. Each ORDER ITEM may be for one and only one PRODUCT
or maybe for one and only one PRODUCT FEATURE. PRODUCT FEATURES
may be ordered via an ORDER ITEM such as a certain COLOR, SIZE, SOFT-
WARE FEATURE, or other product variation that may be included in the order.
These features can be specified via the recursive relationship ordered 
from an ORDER ITEM that is for a product feature that is ordered for an
ORDER ITEM that is for a product feature.

### Important Notes

1. All entities are named in the Pascal case.
like: PartyRole.

2. All fields are named in the Camel case.
like: partyId.

For creating Order Data Model these entities are required:-
### 1. OrderHeader
### 2. OrderItem
### 3. OrderRole
### 4. ContactMech
### 5. OrderContactMech
### 6. OrderContactMechPurpose
### 7. OrderItemShipGroup
### 8. OrderItemShipGroupAssoc
### 9. OrderItemShipGrpInvRes
### 10. PaymentMethod
### 11. CreditCard
### 12. OrderPaymentPreference
### 13. PaymentGatewayResponse
### 14. InventoryItem
### 15. Picklist
### 16. PicklistBin
### 17. PicklistItem
### 18. Shipment
### 19. ShipmentItem
### 20. ShipmentContactMech
### 21. InvoiceItem
### 22. ShipmentItemBilling
### 23. ShipmentStatus
### 24. OrderShipment

### one-nofk:-

No foreign key indices are maintained for the one-nofk relationship, that is the reason why no foreign key constraints apply to a one-nofk relationship.

### 1. OrderHeader:-
An OrderHeader entity is a master entity. In this entity, we stored all related entities' Id. For creating PURCHASE_ORDER or SALES_ORDER type we give" orderTypeId" : "PURCHASE_ORDER" and orderId.

### 2. OrderItem:-
The Order Item entity contains the basic information of the item such as Product Id, Weight of the item, Quantity, etc. Also provides OrderId to connect OrderHeader and OrderItem.

There is a one to Many relationships between OrderHeader and OrderItem entities. 

### 3. OrderRole:-
The OrderRole entity is used to define its RoleType.

There are many too many relationships between Party and OrderHeader.

### Many to Many Relationship

Many-to-many relation is a context-based relationship, it is valid for a certain time. It associates entities like OrderContactMech associates Order and ContactMech.


### 4. ContactMech:-
ContactMech entity is the contact mechanism of a person.

Like: Postal address, Telephone, Email, etc.

### 5. PostalAddress:-
PostalAddress entity has created all types of addresses.

Like: General address, Billing address, Shipping address, Placing Address, etc. Also, give the ContactMechId for connecting the ContactMech entity.

There is a one to one-nofk relationship between ContactMech and PostalAddress.

### 6. TelecomNumber:-
TelecomNumber entity is used to create a contact number.

There is a one to one-nofk relationship between ContactMech and TelecomNumber.

### 7. OrderContactMech:-
The OrderContactMech entity has associated with the Order and ContactMech entities.

### 8. OrderItemShipGroup:
The OrderItemShipGroup entity does the grouping of the items of the order like we ordered 4 items in one order, 2 are Samsung phones and 2 iPhones, if both have different sellers then group the items of both the sellers together and will make it one order. 

### 9. PaymentMethod:-
PaymentMethod Entity is used to define the payment method of the order that we will do the payment COD, UPI, or credit card.

### 10. CreditCard:-
The Credit Card entity is created to pay for the order with the Credit Card.

### 11. InventoryItem:-
The InventoryItem entity is used to manage the items in the inventory, which inventory contains how many items.