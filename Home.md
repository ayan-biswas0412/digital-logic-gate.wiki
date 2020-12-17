### Welcome to the digital-logic-gate wiki!

## Overview 
The main motivation to create this npm based package is to connect the digital electronics simulation domain to the essence of javascript
and also making the simulation of the basic gates simpler. Anyone wishing to contribute is most welcome to the repository.

## Welcome contributors
#### What you need to learn before the start?
You have to know about the basics of digital gates AND, OR, NOT, NAND, NOR, XOR and XNOR.You have to know about the truth table of that particular gate for which you are writing code.

## Current Development
#### Here are some of the gates which are already developed please have a look at them

### AND Gate

The following figure shows the logic diagram of a 2 input AND gate.

![Alt text](https://github.com/ayan-biswas0412/digital-logic-gate/blob/main/docs/images/and-gate.png?raw=true "AND Gate")

Here is the truth table of the above gate.

| A  | B | F = A.B |
| ---|:-:| -------:|
| 0  | 0 | 0       |
| 0  | 1 | 0       |
| 1  | 0 | 0       |
| 1  | 1 | 1       |

#### Usage of the above gate

```jsx
import React, { Component } from 'react'

import { AndGate } from 'digital-logic-gate'

class Example extends Component {
  render() {
    return (
      <div>
        <AndGate input1='0' input2='0' /> // It will give result 0
        <AndGate input1='0' input2='1' /> // It will give result 0
        <AndGate input1='1' input2='0' /> // It will give result 0
        <AndGate input1='1' input2='1' /> // It will give result 1
      </div>
    )
  }
}
```


### OR Gate

The following figure shows the logic diagram of a 2 input OR gate.

![Alt text](https://github.com/ayan-biswas0412/digital-logic-gate/blob/main/docs/images/or-gate.png?raw=true "OR Gate")

Here is the truth table of the above gate.

| A  | B | F = A+B |
| ---|:-:| -------:|
| 0  | 0 | 0       |
| 0  | 1 | 1       |
| 1  | 0 | 1       |
| 1  | 1 | 1       |

#### Usage of the above gate

```jsx
import React, { Component } from 'react'

import { ORGate } from 'digital-logic-gate'

class Example extends Component {
  render() {
    return (
      <div>
        <ORGate input1='0' input2='0' /> // It will give result 0
        <ORGate input1='0' input2='1' /> // It will give result 1
        <ORGate input1='1' input2='0' /> // It will give result 1
        <ORGate input1='1' input2='1' /> // It will give result 1
      </div>
    )
  }
}
```

### NOT Gate

The following figure shows the logic diagram of a NOT gate.

![Alt text](https://github.com/ayan-biswas0412/digital-logic-gate/blob/main/docs/images/not-gate.png?raw=true "NOT Gate")

Here is the truth table of the above gate.

| A  | F = A' |
| ---|:-------:|
| 0  | 1       |
| 1  | 0       |


#### Usage of the above gate

```jsx
import React, { Component } from 'react'

import { NoTGate } from 'digital-logic-gate'

class Example extends Component {
  render() {
    return (
      <div>
        <NoTGate input1='0'/> // It will give result 1
        <NoTGate input1='1'/> // It will give result 0
      </div>
    )
  }
}
```
