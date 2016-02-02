= API changes in Drone 2

== Multiple Drone life cycle scopes
* *Class scoped life cycle*
** Drone will be prepared in the BeforeClass phase and destroyed in the AfterClass phase, resulting in a one instance for all tests.
** For declaration is used an annotation @ClassLifecycle

* *Deployment scoped life cycle*
** Drone will be prepared in the AfterDeploy phase and destroyed in the BeforeUnDeploy phase, resulting in a one instance for all tests belonging to a deployment.
** For declaration is used an annotation @OperateOnDeployment with a defined name of the deployment

* *Method scoped life cycle* 
** Drone will be prepared in the Before phase and destroyed in the After phase, resulting in a fresh instance of drone for every test.
** For declaration is used an annotation @MethodLifecycle


* *_Default scope_*
** For injection point used as a field the Class scope is used as the default scope
** For injection point used as a method parameter of some test method the Method scope is used as the default scope
