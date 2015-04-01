**Matching** is a *question component* bundled with the [Adapt framework](https://github.com/adaptlearning/adapt_framework).  
The learner chooses their answer/s from one or more drop-downs. Upon submission, feedback is provided via the [tutor extension](https://github.com/adaptlearning/adapt-contrib-tutor), if installed. Feedback can be provided for correct, incorrect and partially correct answers.

![The matching component in action.](https://github.com/adaptlearning/documentation/blob/master/04_wiki_assets/plug-ins/images/matching01.gif)

##Installation

**Matching** is bundled with the [Adapt authoring tool](https://github.com/adaptlearning/adapt_authoring). Its installation is also a part of the typical [Adapt framework](https://github.com/adaptlearning/adapt_framework/wiki/Manual-installation-of-the-Adapt-framework#installation) installation. 

If **Matching** has been uninstalled from the Adapt framework, it may be reinstalled.
With the [Adapt Command Line Interface](https://github.com/cajones/adapt-cli) installed, run the following from the command line:  
`adapt install adapt-contrib-matching`

Alternatively, this component can also be installed by adding the following line of code to the adapt.json file:  
`"adapt-contrib-matching": "*"`  
Then running the command:  
`adapt install`  
(This second method will reinstall all plugins listed in adapt.json.)
