Although Symbolic Model Checking helps to deal with the state explosion problem, it doesn't allow to fully get rid of it. Therefore there is a necessity in a feature which can dynamically exclude a set of traces from the NFA before verification. Usually the set includes traces which are known to be valid in terms of property need to be verified.

Usually game model depends on the set of the parameters. Such parameters can be, for example, speed of the hero or size and shape of the battle arena. If the parameters are changed then the game model also must be regenerated. Therefore there is a necessity to separate construction of the parametrized game model from the final game model.

