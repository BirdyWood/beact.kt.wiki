BML Functions are the new kind of HTML tag added by Beact. They bring many tools that make easier to code websites

> [!Note]
> New functions are coming soon!
> Beact is still under development.

## $foreach

| Parameter | Expected | Description                |
| :-------- | :------- | :------------------------- |
| `range` | `int..int` | **Required**. Specified the range of the function. |

> [!TIP]
> `a..b` means `a to b including`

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
<h1>3</h1>
```

## $notExport

Specified if the BML file need to be exported into HTML file

| Parameter | Expected | Description                |
| :-------- | :------- | :------------------------- |

**Example:**
```html
<$notExport>
```

## $import

Importing a file
| Parameter | Expected | Description                |
| :-------- | :------- | :------------------------- |
| src | Relative path of the file | Import the file inside the generated HTML file |

**Exception** for `.bml` file: The function import only components define in the imported file.
> [!WARNING]  
> **Exception** for `.bml` file: The function imports only components defined in the imported file and not all the code.

**Example:**
```html
<$import src="script.js"/>
```
**Output:**
```html
<script>
  // Javascript code
</script>
```