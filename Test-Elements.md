The following page describes the list of available test elements and their properties that are supported by Jyaml. An example YAML fragment is also presented to show usage of the test element.

## TestPlan
### Properties
| Properties      | Type | Description   |
|:-------- |:---- | :-------------  | 
| name     | String | Test plan name  |
| comment  | String  | Test plan description | 
| enabled | Boolean | Is test plan enabled? |
| functionalMode | Boolean  | Functional test mode i.e. save response data and sampler data 
| tearDownOnShutdown | Boolean | Run tearDown Thread Groups after shutdown of main threads |
| serialized | Boolean | Run thread groups consecutively i.e. one at a time | 
| UserVariables| List | User defined variables  |

### Sample Usage 
```
TestPlan:
  name: Test PLan
  comment: Sample test plan
  functionalMode: false
  tearDownOnShutdown: false
  serialized: false
  enabled: false
  UserVariables:
    - App: Sampler
    - Version: 0.1
```

## JSONPathAssertion
### Properties
| Properties      | Type | Description   |
|:-------- |:---- | :-------------  | 
| name | String | Assertion name
| enabled |  String | Assertion description
| comment |  String | Is assertion enabled?
| jsonPath |  String | Assert JSON Path exists
| expectedValue |  String | Expected value
| jsonValidation | Boolean | Additionally assert value
| expectNull |  Boolean | Expect null
| invert |  Boolean | Invert assertion ( will fail if conditions met)
| isRegEx |   Boolean | Match as regular expression

### Sample Usage 
```
JSONPathAssertion:
    name: assertion
    enabled: false
    comment: sample json path assertion
    jsonPath: test
    expectedValue: ABC
    jsonValidation: true 
    expectNull: true 
    invert: true 
    isRegEx: true
```


