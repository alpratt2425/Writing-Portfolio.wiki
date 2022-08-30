<br /> 

This guideline provides instructions for publishing an API to a gateway using Postman. 

***
### Instructions

<details>
<summary> Step 1 - Preparing the Open API specification (OAS) documentation </summary> 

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

***

<details>
<summary> Step 2 - Registering an API  </summary> 

### Register the API to receive publishing credentials.
**a.** Register the API
   1. Login into the [API Registration portal](). 

   2. Enter the following information into the respective fields:
      * API Name
      * BasePath
      * Description 

   3. Click _Submit_

**b.** Copy the publishing credentials and save them in a secure place for future use. 
   1. Click the copy button. 
      * This copies the client ID and secret for both PROD and PreProd environments. 
      * Once you close the Credentials box, you will not be able to view the client secret. **Ensure that it is saved before exiting**. 
      * If the secret is lost, a new one will need to be generated.
  
### Move to Step 3 to obtain a token


</details> 


***

<details>
<summary> Step 3 - Obtaining a Token </summary> 

### Obtain the token required to publish the API via Postman. 

**a.** Download the [_Mock Request_ Postman Collection](), and open the _Token_ request.  

**b.** Enter the client ID and secret, obtained in Step 2, on the _Headers_ tab.

**c.** Enter the environment in the Request URL. Select either _PROD_ or _PreProd_.

**d.** Click _Send_ to generate the token. 
       
**e.** Open the _Auth_ tab and copy the token.  


### Move to Step 3 to Publish the API 


</details> 


***

<details>
<summary> Step 4 - Publishing the API  </summary> 

### Publish the API 
**a.** Open the _Publish_ request and on the _Auth_ tab, paste that token after the word "bearer".

**b.** Enter the client ID and secret, obtained in Step 2, on the _Headers_ tab.

**c.** Enter the environment in the Request URL. Select either _PROD_ or _PreProd_.
       * The environment should match what was used in Step 3.  

**b.** Enter the following information into the request body:
     
```
        {
    "apiType": "[internal, public, third party]",
    "publishingVariable1": "[true or false]"
}
```

<br /> 

| If the API is              | Then enter |
|:---------------------------| :-----------------| 
|| internal |
|| public |
|| third party | 




***

</details> 

<details>
<summary> Step 1 -  </summary> 


***

</details> 

<details>
<summary> Step 1 -  </summary> 


***

</details> 