## Variables
### The name of a variable is a **_noun_**. it should clearly describe, what this variable stores.
❌ bad
```
a
x
data
```
✅ good
```
count
title
platform
```
### If the variable is an array, the name should be in _plural_ form
❌ bad
```
const it = [1,2,3]
```
✅ good
```
const numbers = [1,2,3]
```
### If a variable contains React.Element, it should be _capitalized_
❌ bad
```
const card = ({title, description, image, platform}) => {
```
✅ good
```
const Card = ({title, description, image, platform}) => {
```

## Methods, functions
### The name of the function should start from a **_verb_**
❌ bad
```
const result = (firstValue, secondValue, operator) => {}
```
✅ good
```
const calculate = (firstValue, secondValue, operator) => {}
```
### The method/function should execute **_one_** action. If you write a name `doThisAndDoThat`, _split_ this into two parts `doThis` and `doThat`
❌ bad
```
const filterAndSort = () => {}
```
✅ good
```
const filter = () => {}
const sort = () => {}
```