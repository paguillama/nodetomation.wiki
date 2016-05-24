## Development
### Main grunt tasks
- `server` - lint, build and serve
- `server:docs` - generate and serve frontend documentation
- `test` - build and test
- `release::semver-change` - lint, build, test, compile and change version (semver-change = mayor|minor|patch)

### How can you help?
- [Opening or resolving issues](https://github.com/paguillama/nodetomation/issues),
- [Developing a component](https://github.com/paguillama/nodetomation/pulls),
- Creating a theme

### Browser target
This project targets evergreen browsers.

### Used technologies
Raspberry Pi, Arduino, HTML5, CSS3, ES6, Angular, Node.js, ExpressJS, Johnny-five, MongoDB, Socket-io, Bootstrap, Pm2, Grunt, Bower, Npm, Babel, Browserify, SASS, Angular UI-Router, Karma, Jasmine, NGDocs

## Roadmap
###### Component interactions
We can improve the automation of things if every action and event gives and receives data.

That way a component can use other components data as an input, analyze it, execute some action and return some data to be used be other component. That allows us to create diagrams of "smart" actions, each one of those have more data as input giving a more powerful output.

###### Configuration UIs
Right now there are no CRUD UI for most of the collections stored in MongoDB. People need UIs, we are people, we need them.   

###### More components
It's easy to create physical components wrapping Johnny-Five components, lets do it! There are also tv and air conditioner protocols to wrap.

What about logical components such as notifications services (in the app itself, by mail, tweeting), weather APIs, or 

###### Timeline
It would be nice to track historical data such as temperature, humidity, components actions, and create d3 charts with it.
We can also keep photos and show them as with a date range selector or animating it like a timelapse.
  
###### Safety actions
Send notifications, take reactive actions, or shutdown everything if something is really wrong.

###### Multiple environments
Each component could be placed in a environment, that would help to have an overview of all the environments (eg: a house, factory, or whatever you are automating), and detailed views of our environments (eg: your house front, garden, first floor, etc).

###### Nodetomation as separated modules
Nodetomation solves automation of things, but sometimes that's not enough. It would be great to publish Nodetomation as a set of modules that can be used by third party applications:

The idea is to separate the Nodetomation solution into many parts:
- Nodetomation App: A generic-purpose full stack system. Ready to be deployed to your Raspberry Pi, pc, or mac with your custom configuration.
- Nodetomation Core: The core library that manages components, events, schedules, and actions. Optionally it will publish a rest api.
- Nodetomation UI Components: A set of Angular UI components.
- Nodetomation Components: A core components library (provided by default on Nodetomation Core) and pluggable third party components.

###### Nodetomation Internet server
Access your Nodetomation app from the Internet.