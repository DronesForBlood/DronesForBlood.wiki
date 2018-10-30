# Adding a python unit test module to a ROS package

By convention, tests are added under the _test_ subfolder in the package folder. The test modules are normal python modules that call the python _unittest_ library (this call is wrapped under the `rostest.rosrun()` command. 

The unittest call will look for every class inheriting from _unittest.TestCase_ and will run every function inside, taking into consideration the following rules:

1. _setUp(self)_ is run before each test method is run

2. _tearDown(self)_ is run after each test method is run 

3. Every method named test_<test_name>(self) is considered a test method, and will be run. It must include at least one assert instruction inside (otherwise nothing will be tested).

Once the module is finished, the test can be run as a normal ROS node, with the following instruction (roscore has to be run before):

    rosrun <package_name> <test_module_name>

# Integrating a test inside in the project and running it automatically during compilation

Test integration is a very powerful tool, that allows to detect and locate errors very fast. In ROS, tests can be automatically run every time the project is compiled. In order to run a specific python test, the CMakeLists.txt of the corresponding package has to be modified, adding the following line:

    catkin_add_nosetests(test/<test_name>.py) 

## ROS-node-level integration tests

The last step in order to fully integrate tests in the project is to integrate them in the ROS-node level. This will allow to run them as nodes, in parallel with the rest of the nodes in the project, and hence the interface between the different will be able to be tested.

PENDING!!!!


# Running the developed tests automatically

The tests included in the project can be automatically run when compiling the project with _catkin_make_ just by adding the option to the command:

    catkin_make run_tests