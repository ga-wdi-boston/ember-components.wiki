# Framing

One of the reasons we use Ember is that it stole the best elements from other frameworks. Components were stolen from polymer & angular.

Modeling the user interface using components. We've modeled data on the back end, and now we're going to model the interface, and represent the visual hierarchies that happen within apps. 

Components can have other components in them, and data that is bound to them. Data is bound directly to the DOM. You can use JavaScript to maintain your data instead of having to directly access the DOM.

## Diagram

From ember igniter - has two tutorials that are really good on this site. 
What are the design principles can we learn from this diagram?
The first entry point happens in the route handler - that's the first place data enters our app and is injected directly into the template. Blue arrows are data being bound in our app.
Component hierarchy - outer layer gets data injected. Data then gets bound down into the main content area (the biggest portion of our view state. 
Then we bind data to different pieces of the user interface. We give them different names based on functionality. Components are named pieces of our UI.

### Two ways to talk about templates & components
Casually - template files associated with components or routes. Where we put the markup.
Linked - it's best to think about components and templates as **one unit**. The thing you think of as HTML **isn't**. Ember doesn't treat it as straight html. The component is a big javascript file. One part of that is a string of html, and in a different file, but it's all part of the same thing.

## Listr
There are boxes around pieces of the UI. The red box is **either** a route or a component. It's the first place data gets injected into our app. The green box is around a piece of UI, it's a whole list. The blue box is around another piece of my UI, a list item.
Ember is a good choice for building an app from a wireframe.


#### Important
All components must have two words separated by a hyphen. This is to avoid conflicts with HTML5.

## Whiteboarding
Our listr-app is it's own custom HTML tag. This is the outside wrapper.
I want all the lists in my app to be organized and styled in the same way. So I have a listr-list component. 
Convention is that the first word is the name of your app.
We then make a listr-list-item component.

When I ask you to model a UI using components, you first generate a wireframe, and use that wireframe to create a component hierarchy. 
When components are nested visually, they may also need to be nested in the file system. One of the things you should think about if they should be siblings or children.

## Planning
Planning is hugely important when using this framework. Ember can be greatly helpful for starting apps from the frontend, because it allows you to plan before knowing exactly what you'll get from the API. 

#### Vocab - shim
A component shim is a route template that only has a single component in it.

# Code-Alongs / Labs
I pointed out common ember issues as I went through, and demonstrated some of them. I put a list of common problems and things to try on the board, and this seemed to help people solve their own problems.



