# Pary Table

```json
{
    "data" : [{
        "paty_id" :"10111",
        "first_name": "Mayank",
        "last_name" : "Verma",
        "nick_Name" : "Mayank",
        "gender" : "Male",
        "birth_Date" : "27-12-1999",
        "Age" : "23 yrs",
        "height" : "5.8 ",
        "weight" : "52kg",
        "social_Security_Number" : "0731-234565",
        "Occupation" : "Software Developer"
    }]
}
```
### Insert Query

***party***
~~~~sql
Insert into Party ( Party_id, Party_Type_id, description)  values("10111", "Person", "person");
~~~~
***party role***
~~~~sql
Insert into PartyRole(Party_id, Role_type_id) values("10111","Person");
~~~~

***party Type***
~~~~sql
Insert into PartyType (party_type_id,Parent_type_id, description) values("person","Person_group"/null, "person");
~~~~

***Role Type***
~~~~sql
Insert into RoleType (role_type_id, parent_type_id, Has_table, description) values("Person","Person","Y", "person details");
~~~~

***Person***
~~~~sql
Insert into person ( Party_id, First_Name, Last_Name, Gender, Birth_Date,  Height , Weight, Social_Security_Number, Occupation) values("10111", "Mayank" , "Verma",  "M", "1999-12-27", "5.8", "52", "0731-234565", "Software Developer");
~~~~


