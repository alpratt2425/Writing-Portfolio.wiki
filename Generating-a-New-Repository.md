<br /> 
These instructions provide steps to create a new repository for your open API. (?12)

*** 

### Instructions: 

[node.js](https://nodejs.org/) is required for this process. Ensure it has been installed before proceeding. (?13)

<br />

### Generate a new Open API repository (?12)

### a. Determine if you would like to install the file globally, (?1), or (?2). <br />

| If you wish to install the file  | Then install |
|:----------| :------------------| 
| Globally  | `npm install -g create-openapi-repo` (?3) in the (?5)  | 
| (?1)      | `create-openapi-repo` (?4) in the (?5) |
| (?2)      | [npx](https://medium.com/@maybekatz/introducing-npx-an-npm-package-runner-55f7d4bd282b) in the (?5) |

<br />


### b. Determine if you will create a new open API definition or use an existing definition to initialize your project. (?5)

<details>
<summary> 1. Create a new open API definition </summary>


### Create a new GitHub Repo. <br />
See [Create a New Repository on GitHub](https://help.github.com/articles/create-a-repo/#create-a-new-repository-on-github) for further details.
 
**a.**  Log into GitHub.

**b.**  Click the _New_ button.

**c.** Fill out the following information:

   * 
   * 
   * 

<br /> 

_figure 1_  <br /> <br /> 

**d.** Click on the _Create New Repository_ button.  

### Move to **Step C** to initialize project

*** 

</details>


<details>
<summary> 2.  Use a previous open API definition </summary>


### Upgrade previous definition.

**a.** Migrate the previous open API repository with the migration tool. (?7)

1. 
2.
3.

**b.** Run `npx create-openapi-repo --migrate-2-3` in the _root_ folder of the repo. (?8)
 
1. 
2.
3.

**c.** Migrate plugins by manually adding them to the _transformers_ folder. (?9)

1. 
2.
3.


### Move to **Step C** to initialize project

***

</details>

<br />

### c. Initialize Project (?10)

   1.
   2. 


<br /><br />
**_e.g._**

 `npx create-openapi-repo` (?11)

   * Remove "npx" if you installed globally. 

<br /><br />

<details>

<summary> Questions for subject matter expert </summary> 

Draft v.1 Questions: 

?1 & ?2 - If it is not installed globally, how is it installed? Locally? Where is it installed - the Node.js? Are there any benefits or risks to the install location? 

?3 & ?4 - Missing links. Where can I find the files to install?

?3-?5 - Where am I installing these files?

?6 - Are there more questions other than new or previous definition? If so, what are they and how do I answer them? 

?7 - What is the migration tool? How do you use it? Where is it located? Feels like there are steps missing. Are there steps? Or do you simply run the file in the root folder and then manually migrate in the transformer folder. 

?8 - How do you run this in the "root" folder? How do you get to the root folder? Is this the migration process noted in Step 1? Is there a link missing?  I would like a screenshot and more steps. 

?9 - Where is the "transformer" folder located? Are there steps missing?  I would like a screenshot and further details. 

?10 - After you have created a new Git Repo or upgraded the previous definition, then what? Missing next steps. 

?11 - Writer says he will use this in an example. It doesn't appear that any example was given. What is this an example of?  Writer didn't explain any steps in the example or provide a screenshot / diagram/ infographic. 

?12 - I don't feel like this title is accurate. It is only one component of this set of instructions. I feel like _Setting up an Open API Definition_ or _Initializing a New Open API Project_ would be a better fit. 

?13 - If node.js is not the location to install the files, then there should be a note as to why this is required to proceed or where it is used.  

</details> 