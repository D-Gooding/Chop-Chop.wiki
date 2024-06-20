## Vue.js

We have chosen to use Vue.js as our frontend for this project. Vue.js has many advantages for our group especially during the development stage of our project:

**Flexibility**

Vue.js is generally hosted as a web app - this makes it easier to access on any device and means we can use powerful browser dev-tools and extensions in order to debug our application. In addition to this, Vue can also be bundled as an electron app (using node.js with tha package `vue-electron-builder`). Electron apps can be used on many platforms and can be run locally (on-device), the only platform being unaccounted for is IOS.

This feature of Vue gives us the option to easily pivot to a web app if our development requires or allows us to make an electron app. 

**Easy to Learn**

Vue is quite an easy framework to learn with minimal boilerplate. The code is clean and concise to write and is only second to Svelte as a framework.

**(Reactive) Component based**

Being able to make components is very desirable for any development since we will have a lot of repeating features which we can modularise and reuse thanks to vue. This means we don't repeat ourselves in our code as much helping to keep our codebase clean.

Reactivity in Vue also helps us since we will be making a lot of api calls so Vue's `computed` function allows for us to quickly and easily change information on the app when it's updated through API responses.

**lightweight**

Lastly, Vue is lightweight. This is useful since, although our user story includes an inbuilt device, during development and testing it may have to run on devices that are not as powerful.

**Familiarity**

Additionally, we have a couple group members who are already proficient in Vue.js, in order to play to our strengths it was wise to chose a frontend framework we are already familiar with.

## SCSS

We have also decided to use SCSS for styling our page templates and components.

CSS - simple syntax with selectors, properties and values

SCSS - a superset of CSS. Provides additional features and functionalities that are not available in regular CSS (e.g. variable, nesting, and mixins).

We have decided that using SCSS within the project would benefit us due to its enhanced features and flexibility. With the extra features available, code can be maintained easily and make our development more efficient by the use of mixing and variables. 

## BEM Coding Standards

**What is BEM**
The BEM (Block Element Modifier) methodology is a popular naming convention for classes in HTML and CSS. Its goal is to help developers better understand the relationship between the HTML and CSS in a given project.

**Benefits**
- Provides consistency within code 
- Improves code readability
- Can manage and differentiate between components and their corresponding styles creating a more robust and maintainable codebase. 
- Can reuse code easily and add modifications to existing code when needed 
