<br /> 
These instructions provide steps for creating an open API definition, including repository set up and project initialization. 

*** 

### Instructions: 

[node.js](https://nodejs.org/) is required for this process. Ensure it has been installed before proceeding. (?13)

<br />

### Create a new Open API definition (?12)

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

**c.** Select a repository name that reflects the open API (See _figure 1_ below).

**d.** Chose _Public_ for the repository type to provide access to others.

**e.** Check the box to _Add a README file_ to add a description of the open API and other user information.

**f.** Click the _Create Repository_ button.  

![New Git Repo](https://user-images.githubusercontent.com/112105251/188033736-e519f3e5-223b-45fc-874b-f4da8added28.png)<br /> 

_figure 1_  <br /> <br /> 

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

### c. Initialize open API project. (?10)

   1.
   2. 


<br /><br />
**_e.g._**

 `npx create-openapi-repo` (?11)

   * Remove "npx" if you installed globally. 

<br />


***

<details>

<summary> Questions for subject matter expert </summary> 

<br /> 

### Draft v.1 Questions: 

?1 & ?2 - If it is not installed globally, how is it installed? Locally? Where is it installed - the Node.js? Are there any benefits or risks to the install location? 

?3 & ?4 - Missing links. Where can I find the files to install?

?3-?5 - Where am I installing these files?

?6 - Are there more questions other than new or previous definition? If so, what are they and how do I answer them? 

?7 - What is the migration tool? How do you use it? Where is it located? Feels like there are steps missing - or is step 2 and 3 the migration? 

?8 - How do you run this in the "root" folder? How do you get to the root folder? Is this the migration process noted in Step 1? Is there a link missing?  I would like a screenshot and more steps. 

?9 - Where is the "transformer" folder located? Are there steps missing?  I would like a screenshot and further details. 

?10 - After you have created a new Git Repo or upgraded the previous definition, then what? Missing next steps. Need screenshots and details. 

?11 - Writer says he will use this as an example. It doesn't appear that any example was given. What is this an example of?  Writer didn't explain any steps or provide any context in the example. Needs a screenshot/ diagram/ infographic. 

?12 - I don't feel like Generating a new Repository was a correct title. It is only one component of this set of instructions. I feel like _Setting up an Open API Definition_ or _Initializing a New Open API Project_ would be a better fit. I went with Generating a New Open API Definition for v.1.

?13 - If node.js is not the location to install the files, then there should be a note as to why this is required to proceed or where it is used.  

</details> 