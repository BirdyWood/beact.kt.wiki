### Custom Beact Project


**File 1: home.bml**
```html
<$import src="script.js"/>

<:BigTitle content="BigTitle_content">
    <h1><#BigTitle_content/> - <#Name/></h1>
    <hr />
</:BigTitle>

<Layout title="Test">
  <$foreach range="10..20">
    <BigTitle Name="Title"><#times/></BigTitle>
  </$foreach>
</Layout>
<:Login content="Login_content">
    <input />
    <b><#Login_content/></b>
    <input />
</:Login>
```

**File 2: custom_home.bml**
```html
<$import src="test.bml"/>
<script src="script.js"></script>

<$foreach range="0..10">
    <div><#times/></div>
</$foreach>
<div test="hello">
    hellos
    <b>HA</b>
    <br/>
    <button>text</button>
    <div class="heelo">
        <b>Super cool</b>
    </div>
    <Login>
      <button>J'achète</button>
    </Login>
</div>
<script>
    console.log('hello')
</script>
```


**Appendix 1: script.js**
```js
alert("Hi! how are you?")
```

