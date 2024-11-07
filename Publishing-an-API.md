
**These instructions, Postman Collection, links, and infographics were created as a sample technical writing document. It is in no way intended to demonstrate a true process or violate any copyrights or protected proprietary information. Some links were redacted for this purpose**

***

# Publishing an API


This guideline provides instructions for publishing an API to a gateway using Postman. It is intended for internal software engineers in the API Domain. 

View this process in the [API Lifecycle](https://github.com/alpratt2425/Writing-Portfolio/blob/main/API%20Lifecycle%20v.1.png). 

#### Prerequisites 

Teams that wish to publish their APIs must first:
1. Confirm the appropriate gateway using the [API registration portal]().
2. Obtain approval for API name ([see API standardization]()).
3. Complete required descriptions in OAS documentation ([see API standardization]()). 

***

## Instructions

### Step 1

Prepare the Open API specification (OAS) documentation.

<details>
<summary> Click for instructions </summary> 

### Prepare the API's OAS document for publishing.
**a.** Ensure it meets API quality and security guidelines.
   * See the [API Quality Guidelines]()
   * See the [API Security Guidelines]()

**b.** Test the OAS against the API Linter to determine if there are any fails.
   * The Linter checks against rules applied to the following:
      * API Name
      * API description
      * Technical contact name
      * basePath
      * Controller name & descriptions
   * See the [API Linter Guide]() for instructions.

### Move to Step 2 to Register the API


</details> 


### Step 2

Register the API.

<details>
<summary> Click for instructions  </summary> 

### Register the API to receive publishing credentials.
**a.** Register the API.
   1. Login into the [API Registration portal](). 

   2. Enter the following information into the respective fields:
      * API Name
      * BasePath
      * Description 

   3. Click _Submit_.

**b.** Click the copy button, and save the publishing credentials in a secure place for future use. 

   * This copies the client ID and secret for both PROD and PreProd environments. 
   * Once you close the _Credentials_ box, you will not be able to view the client secret. **Ensure that it is saved before exiting**. 
   * If the secret is lost, a new one will need to be generated.
  
### Move to Step 3 to obtain a token


</details> 


### Step 3

Obtain a token.

<details>
<summary> Click for instructions </summary> 

### Obtain the token required to publish the API via Postman. 

**a.** Download the [_Mock Request_ Postman Collection](), and open the _Token_ request.  

**b.** Enter the client ID and secret, obtained in Step 2, on the _Headers_ tab.

<img src="https://user-images.githubusercontent.com/112105251/187543502-3c0d8332-6b30-44d0-a4cd-674e9481e0cf.png" width="1050" height="400"> <br />
<sub> _figure 1_ - Postman Headers tab </sub> <br /><br />

**c.** Replace "my_variable" with the environment in the Request URL. Select either _PROD_ or _PreProd_.

**d.** Click _Send_ to generate the token. 
      
**e.** Open the _Auth_ tab and copy the token. 
 
<img src="https://user-images.githubusercontent.com/112105251/187543505-5340278b-6b26-408b-bdbd-c645ebda96dd.png" width="1050" height="400"> <br />
<sub> _figure 2_ - Postman Token tab </sub> <br /><br />

### Move to Step 3 to Publish the API 


</details> 

### Step 4

Publish the API.

<details>
<summary> Click for instructions </summary> 

### Publish the API 
**a.** Open the _Publish_ request and on the _Auth_ tab, paste that token after the word "bearer".

<img src="https://user-images.githubusercontent.com/112105251/187543504-6a426a75-ab4f-4986-80a1-a23240e57eb5.png" width="1100" height="300"><br /> 
<sub> _figure 3_ - Postman Auth tab </sub><br /> <br /> 

**b.** Add the client ID and secret, obtained in Step 2, on the _Headers_ tab.

**c.** Enter the environment in the Request URL. Select either _PROD_ or _PreProd_.

   * The environment should match what was used in Step 3.  

**d.** Copy the following code block into the request body (see _figure 4_ below):
   
   * Enter _true_ if the API has scopes.
   * Enter _false_ if the API does NOT have scopes. 
   * Use the table for further directions.
     

```
        {
    "apiType": ["internal", "public", "third party"],
    "publishingVariable1": [true or false]
}
```

<br /> 

| If the API is              | Then enter |
|:---------------------------| :-----------------| 
|Restricted and accessed only by team members within the network | "internal" |
|Restricted and accessed only by parties with a designated partnership  | "third party" | 
|Open and externally available to the public <br /> | "public" |


<br />

<img src="https://user-images.githubusercontent.com/112105251/191603512-096a974b-fa79-48ab-b19a-ce2022a10e12.png" width="1100" height="350"> <br /> 
<sub> _figure 4_ - Request body </sub><br /> <br /> 


</details> 


***

## Resources

<details>
<summary> Click to view </summary>

### Documents & Resources

   * [API Quality Guidelines]()
   * [API Security Guidelines]() 
   * [API Linter Guide]()
   * [_Mock Request_ Postman Collection](https://github.com/alpratt2425/Writing-Portfolio/blob/main/Mock%20Collection.postman_collection.json)
   * [API Lifecycle Infographic](https://github.com/alpratt2425/Writing-Portfolio/blob/main/API%20Lifecycle%20v.1.png)
   * [API Registration portal]()


### User Support

All user support requests should be directed to: 

   * **User support community channel:**
   * **Website:**
   * **Subject Matter Expert:**
   * **Author:** A PRATT


</details>


***

## Version History 

<details>
<summary> Click to view </summary>
<br /> 

### Version History Table

|Version| Date | Description |Author   | 
|---    | ---  | ---         | ---     |
|v.1    | 8/25/22 | Initial version    | A PRATT |
|v.1.1  | 8/27/22 | Step 2 - Updated Portal link with PROD URL. | A PRATT |
|v.1.2  | 8/31/22 | Added link to infographic | A PRATT |

</details>

