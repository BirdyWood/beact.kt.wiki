Beact bring a new way to write code: **Components**

# How use?
## Simple use
To define a component, you need to use the new tag `<:name> ... </:name>` where you replace `name` by the name of your component.

Then, you write your BML code inside the tags.

**Examples:**
In this example, we define a component named `BigTitle` which shows a hello world title
```xml
<:BigTitle>
  <h1>Hello World</h1>
</:BigTitle>
```

**To use your components** somewhere else in your code, you need to use a basic tag with the name of your component that you want like:

```xml
<BigTitle/>
```

## Using args
### Common arguments
There are some common arguments to customize your components.
The first and the most basic argument is `content` to define in the same time when you define your component. Inside this argument, you specify the name of your variable to import the children wanted, like:

```xml
<:BigTitle content="sectionContent">
  ...
</:BigTitle>
```

and now to use use the content define in your components, you will use a BML Variable like: 
```xml
<:BigTitle content="sectionContent">
    <h1>Hello World</h1>
    <#sectionContent/>
</:BigTitle>
```

**To use your components** somewhere else in your code, you need to use a basic tag with the name of your component that you want like:

```xml
<BigTitle>
  <p>A big description...</p>
</BigTitle>
```

### Custom arguments
In addition to the commons arguments, you can create your customs arguments. To do it, you will add the name of your argument inside a BML Variable for example if we want to use a custom argument named `titleSection`, you need to do that: 

```xml
<:BigTitle content="sectionContent">
  <h1><#titleSection/></h1>
  <#sectionContent/>
</:BigTitle>
```

**To use your components** somewhere else in your code, you need to use a basic tag with the name of your component that you want like:

```xml
<BigTitle titleSection="">
  <p>A big description...</p>
</BigTitle>
```

# Pre-imported Components
Some components are pre-imported and you can use these components without importing them. Here are the pre-imported components: 

### Layout
```xml
<:Layout content="body">
  <!DOCTYPE html>
  <html>
    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <title><#title/></title>
    </head>
    <body>
      <#body/>
    </body>
  </html>
</:Layout>
```