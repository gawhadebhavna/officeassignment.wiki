**Party Data Model**

“Party”:
{

“partyId” : “01bhavna”,

“partyTypeId” : “PERSON”,

“customer”:
{

“customerPartyId” : “01bhavna”,

“firstName” : “bhavna”,

“lastName”: “gawhade”,

“gender”: “female”,

“birthDate” : “29-02-2000”,

“height” : “175”,

“weight” : “50”,

“occupation” : “Software Engineer”

}

"roleType”:

{

“roleTypeId” : “Customer”,

}

“partyRole” :

{

“partyId” : “01bhavna”,

“roleTypeId” : “Customer”

}

“contactMech” :

{

“contactMechId” : “GENERAL_01”,

“contactMechTypeId” : “POSTAL_ADDRESS”

}

"postalAddress” :

{

“contactMechId” : “GENERAL2022”,

“toName”: “bhavna gawhade”,

“address1”: “At Betul”,

“city”: “Betul”,

“postalCode” : “486664”,

“countryGeoId” : “IND”

“stateProvinceGeoId” : “MP”

}

“partyContactMech” :

{

“partyId” : “01bhavna”,

“contactMechId” : “GENERAL_01”

“fromDate” : “2022-04-13 00:00:00.000”

}

“ContactMech” :

{

“contactMechId” : “EMAIL_01”,

“contactMechTypeId” : “EMAIL_ADDRESS”,

“infoString” : “gawhade@gmail.com”

}

“PartyContactMech” :

{

“partyId” : “01bhavna”,

“contactMechId” : “EMAIL_01”

“fromDate” : “2022-04-10 00:00:00.000”
}

}

## **Queries to insert the data** ## 
01:-insert into Person (party_Id,first_Name,last_Name,gender,birth_Date,height,weight,Occupation)
values(‘01bhavna’,‘bhavna’,‘gawhade',‘F’,‘2000-02-29’,175,50,‘Software Engineer’)

02:-insert into Role_Type(role_Type_Id) values (‘Customer’)

03:-insert into Party_Role (party_Id,role_Type_Id)values(‘01bhavna’,‘Customer’)

04:-insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values(‘GENERAL_01’,‘POSTAL_ADDRESS’)

05:-insert into Postal_Address(contact_Mech_Id,to_Name,address1,city,postal_Code,country_Geo_Id,state_Province_Geo_Id) values(‘GENERAL_01’,‘bhavna gawhade’,‘At Betul’,‘Betul’,‘486664’,‘IND’,‘MP’)

06:-insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values(‘01bhavna’,‘GENERAL_01’,‘2022-04-13 00:00:00.000’)

07:-insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID,info_String) values(‘EMAIL_01’,‘EMAIL_ADDRESS’,‘gawhade@gmail.com’)

08:-insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values(‘01bhavna’,‘EMAIL_01’,‘2022-04-13 00:00:00.000’)
