Although Symbolic Model Checking helps to deal with the state explosion problem, it doesn't allow to fully get rid of it. Therefore there is a necessity in a feature which can dynamically exclude a set of traces from the NFA before the verification. Usually the set includes traces which are known to be valid in terms of property to be verified. For, example if the property checks an opportunity to reach a particular point in the map by a hero using move action than traces which contain other actions can be excluded.

Usually game model depends on the set of the parameters. Such parameters can be, for example, speed of the hero or size and shape of the battle arena. If the parameters are changed then the game model also must be regenerated. Therefore there is a necessity to separate construction of the parametrized game model from the final game model.

Based on formulated requirements input is represented by three parts: path to parametrized game model (template) file, path to game specification file and path to file with test cases. 

Template file contains code in NuSMV language representing the game model, but explicit values of parameters are substituted with tags. Tag is a valid identifier (can contain ascii letters or `_`) surrounded with `@` symbol. For example, `@moved@`. An example of the template for the Penguin Clash game can be found [here](https://github.com/RZRussel/statemachinegenerator/blob/master/resources/template.smv). 

Specification file contains text in [YAML](https://en.wikipedia.org/wiki/YAML) format defining arguments needed to generate values for parameters from the template. Also specification file can contain a list of (key, value) pairs to provide default values for parameters. The list is passed under `insertions` key. The key consist of two parts separated by `.`: module name and tag. For example, under the key `Penguin.moved` list contains default value for the `moved` tag from the `Penguin` module. Any string can be provided as a value.  An example of the specification for the Penguin Clash game can be found [here](https://github.com/RZRussel/statemachinegenerator/blob/master/resources/specification.yaml).

Last ingredient to generate final game model is a test case. Test case is represented as NuSMV module containing game's initial configuration, transition block and definition of the LTL or CTL properties to verify. An example of test cases for the Penguin Clash game can be found [here](https://github.com/RZRussel/statemachinegenerator/blob/master/resources/movement_behavior.smv).

High level view on work of the Safegame tool is provided below.

![Safegame tool sequence diagram](http://i66.tinypic.com/a2rfi0.png)

There are three main components are involved in final model creation process: parser, generators and compiler.

Parser component is responsible for transforming data extracted from specification, template and test case files to internal representation to perform further processing.

![Static view to parser component](http://i63.tinypic.com/28stwde.png)

As can be seen from the static view template file is parsed to the VerificationTemplate object. Simple finite state machine is implemented to separate module's code from the single file. From each module code tags are extracted and Replacement objects are created. The same finite state machine implementation as for template file is used to extract module code from the test case file and encapsulate code string for each test case into single NuSMVModule object. YAML data from the specification file is transformed to the Specification object which contains game actors' parameters and default values for tags. Static view of the Penguin Clash game specification is presented below.

![Static view of the Penguin Clash specification](https://i.imgur.com/sdmLqWa.png)

![Static view of the generator component for the Penguin Clash game](https://i.imgur.com/W2Mbez8.png)