BML Variables are useful to use the same value in several parts of your code. They are use also in Components for customing them. 

## How to define?
To define a variable, it's simple. Just write its name and set the initial value like:
```xml
<#name set="hello"/>
```


## How to use?
To use a variable, you just need to write it like:

**Directly in the code:**
```xml
<#name/>
```

**Or in an attribute:**
```xml
<input type="text" placeholder="<#name/>"/>
```