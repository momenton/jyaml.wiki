Jyaml /ˈjaməl/ is a framework for designing and building Apache JMeter scripts with YAML. It is a 100% pure Java application built on JMeter's API and uses YAML to represent JMeter's JMX scripts in a human-readable form.

Jyaml improves the experience of JMeter by providing a simple way to build and configure composable JMeter scripts.. It removes the complexity of working with JMeter's scripts in a team environment, no more managing difficult merge conflicts and adds the ability to build composable scripts. Automation is simplified as you just need to work with YAML instead of having to configure JMeter's jmx files.

_Step 1: Clone it_
```
git clone https://github.com/momenton/jyaml.git
cd jyaml
```
_Step 2: Create config_

Create an helloworld.yaml file:
```
TestPlan:
  name: Hello World!
  UserVariables:
    - App: Sampler
    - Version: 0.1
```
_Step 3: Build JMeter script_

Build helloworld.jmx script:
```
gradlew buildJmx --args="--i helloworld.yaml"
```

_Step 4: Dive deeper_

Check out [samples](https://github.com/momenton/jyaml/tree/master/samples/basic) or [yaml configuration](https://github.com/momenton/jyaml/wiki/Test-Elements).
