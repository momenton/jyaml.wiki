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


