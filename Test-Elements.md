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

# Assertions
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

## JSR223Assertion
### Properties
| Properties      | Type | Description   |
|:-------- |:---- | :-------------  | 
| name | String | Assertion name
| enabled |  String | Assertion description
| comment |  String | Is assertion enabled?
| fileName|  String | Script file (overrides script)
| parameters|  String | Parameters passed to script
| scriptLanguage|  String |  Script langauge (groovy \| java \| javascript \| jexl \| jexl2 \| js \| nashorn)
| cacheKey|  Boolean | cache compiled script if available
| script|  String | script

### Sample Usage 
```
JSR223Assertion:
    name: assertion
    enabled: false
    comment: sample assertion
    fileName: test
    parameters: ABC
    scriptLanguage: groovy 
    cacheKey: true 
    script:  def(){}
```

## ResponseAssertion
### Properties
| Properties      | Type | Description   |
|:-------- |:---- | :-------------  | 
| name | String | Assertion name
| enabled |  String | Assertion description
| comment |  String | Is assertion enabled?
| assumeSuccess | Boolean | Ignore status
| useOr  | Boolean | Use OR for pattern matching rules
| useNot  | Boolean | Use NOT for pattern matching rules
| matchingRule |  String | Pattern matching rule Contains \| Matches \| Equals \| Substring
| fieldTest |  String | Field to Test textresponse \| responsecode
| testStrings | List | List of patterns to test

### Sample Usage 
```
ResponseAssertion:
    name: assertion
    enabled: false
    comment: sample assertion
    assumeSuccess: true
    useOr: true
    useNot: true 
    matchingRule: equals
    fieldTest: responsecode
    testStrings:
    - 200
```


# Configuration
## JDBCDataSource
### Properties
| Properties      | Type | Description   |
|:-------- |:---- | :-------------  | 
| name | String | Test element name
| enabled |  String | Test element description
| comment |  String | Is element enabled?
| autoCommit| Boolean | Auto commit
| checkQuery|  String | Validation query
|    dbUrl|  String | Database URL
|    connectionAge|  Integer | 
|   password|  String | Password
|    driver|  String |
|    keepAlive| Boolean | 
|    poolMax |  Integer | max number of connections
|    timeout|  Integer |
|    transactionIsolation|  String |
|    trimInterval |  Integer | 
|    dataSource|  String |
|    userName|  String | Username

### Sample Usage 
```
JDBCDataSource:
    name: Data source 
    enabled: false
    comment: Sample data source
    autoCommit: true
    checkQuery: SELECT 1
    dbUrl: jdbcdriver
    connectionAge: 12
    password: dummy
    driver: sqlserver
    keepAlive: true
    poolMax: 100
    timeout: 10
    transactionIsolation: default
    trimInterval: 100
    dataSource: data
    userName: test
```





