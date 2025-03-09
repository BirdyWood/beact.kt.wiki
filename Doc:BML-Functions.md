### Summary : 
1. [$foreach](#foreach)
1. [$notExport](#notexport)


## $foreach

| Parameter | Expected | Description                |
| :-------- | :------- | :------------------------- |
| `range` | `int..int` | **Required**. Specified the range of the function. `..` -> `a until b` |

**Example:**
```html
  <$foreach range="0..3">
    <h1><#times/></h1>
  </$foreach>
```
**Output:**
```html
    <h1>0</h1>
    <h1>1</h1>
    <h1>2</h1>
```

## $notExport

Specified if the BML file need to be exported into HTML file

| Parameter | Expected | Description                |
| :-------- | :------- | :------------------------- |

**Example:**
```html
  <$notExport>
```