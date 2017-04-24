# `MODEL-VIEW-CONTROLLER Architecture`

>Model–view–controller (MVC) is a software architectural pattern for implementing user interfaces on computers. It divides a given application into three interconnected parts in order to separate internal representations of information from the ways that information is presented to and accepted from the user. The MVC design pattern decouples these major components allowing for efficient code reuse and parallel development.
Traditionally used for desktop graphical user interfaces (GUIs), this architecture has become popular for designing web applications and even mobile, desktop and other clients.Popular programming languages like Java, C#, Ruby, PHP and others have popular MVC frameworks that are currently being used in web application development straight out of the box.
Components
`The model` is the central component of the pattern. It expresses the application's behavior in terms of the problem domain, independent of the user interface. It directly manages the data, logic and rules of the application.
`A view` can be any output representation of information, such as a chart or a diagram. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants.
The third part, `the controller`, accepts input and converts it to commands for the model or view

 `The application uses a Model-View-Controller architecture. `
***
## `Advantages`
1. `Simultaneous development`
* Multiple developers can work simultaneously on the model, controller and views.
2. `High cohesion`
* MVC enables logical grouping of related actions on a controller together. The views for a specific model are also grouped together.
3. `Low coupling `
* The very nature of the MVC framework is such that there is low coupling among models, views or controllers
4. `Ease of modification`
* Because of the separation of responsibilities, future development or modification is easier
Multiple views for a model - Models can have multiple views




