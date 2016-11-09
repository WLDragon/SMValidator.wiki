# 选项及说明
## 全局选项
``` javascript
SMValidator.config({
  required: '', //表示字段必填的提示消息
  async: '', //表示字段需要异步验证的提示消息
  short: false, //submit提交时是否短路验证
  disinput: false, //是否禁用输入变化时验证
  disblur: false,  //是否禁用失去焦点时验证
  focus: false, //input获得焦点时清除样式
  manul: false,  //是否手动使用js验证
  failStyle: null,  //验证失败时给input添加的style属性，设置为true则禁用此属性
  failHtml: '',  //显示消息的html模板，自动添加到input的后面，如果是选择器则只会把消息填到选择的标签里
  failCss: ['error', '+error'],  //验证失败时给input添加的样式类名，+号表示往上一层，把样式添加到父标签
  passStyle: null,
  passHtml: '',
  passCss: '',
  rules: {
    rule1: [/abc/, 'message'],  //数组形式的规则，第一项是正则表达式，第二项是验证失败时显示的消息
    rule2: function(val, param2, param3, ...) {
        return /abc/.test(val) || 'message';  //函数形式的规则，第一个参数为input的值，其他参数可选
    }
  }
})

/**
设置了manul:true，需要手动验证
options {
  forceFlag //强行设置验证结果，0没验证 1通过 2失败
  locate //是否定位到第一个验证失败的表单
  short //是否遇到验证失败的表单后就跳出
  asyncMessage //服务器返回来的消息，用于设置带有async属性的验证
}
*/
SMValidator.validate([input]｜selector, options);  //手动验证，可传入input数组或选择器描述符

//重新设置表单为没验证状态
SMValidator.reset([input]｜selector);  //可传入input数组或选择器描述符
```

## 局部选项
``` javascript
var smv = new SMValidator('querySelector', {
  required: '',
  async: '',
  short: false,
  disinput: false,
  focus: false,
  disblur: false,
  manul: false,
  failStyle: null,
  failHtml: '',
  failCss: '',
  passStyle: null,
  passHtml: '',
  passCss: '',
  rules: {},
  fields: {
    //fields里的属性名对应input的name
    //值可以是"数组、函数、字符串和对象"四种类型!
    //数组和函数规则请看上面的全局选项，fields里的所以函数规则的函数都只有val一个参数
    //字符串规则请看下面的HTML选项
    field1Name: [/abc/, 'message'],
    field2Name: function(val){ return /abc/.test(val) || 'message';},
    field3Name: '/abc/i/message|rule1|rule2(0,10)|disblur|manul|async|required',
    field4Name: 'failStyle(...)|failCss(error,+error2)|failHtml(!...)|passStyle(...)|passCss(...)|passHtml(!...)',
    field5Name: {
      rule: 'rule1|rule2(0,10)'或Array或Function,  //字符串类型仅限于规则名，不支持required等特性
      failStyle: null,
      failHtml: '',
      failCss: '',
      fail:null, //验证失败时的回调函数fun(msg){}，绑定this为input
      passStyle: null,
      passHtml: '',
      passCss: '',
      pass: null, //成功时的回调函数，绑定this为input
      required: false, //boolean or string
      async: false, //boolean or string
      manul: false,
      disinput: false,
      focus: false,
      disblur: false
    }
  },
  submit: function(valid, form) {
    //如果设置了commit属性，且querySelector中存在form，则需要手动提交该form
    //所有input验证成功后valid为true
    if(valid) form.submit();
  }
});
```

## HTML选项
``` html
<input data-rule="/abc/i/message|rule1|rule2(0,10)|disblur|!focus|manul|async">
<input data-rule="required|failStyle(...)|failCss(+..)|failHtml(!...)|passStyle(...)|passCss(++.)|passHtml(!...)">
```
- / 正则规则，/abc/message或/abc/i/message

- `rule1|rule2(0,10)`自定义验证规则的函数名，不带参数或带任意参数

- `failStyle(...)` eg. `failStyle({'color':'red'})`

- `failCss(...)` eg. `failCss(error,+error)`
  "+"表示样式应用到input的父节点，一个"+"表示往上一层，可以多个连在一起

- `failHtml(...)` eg. `failHtml(<div></div>)或failHtml(#divId)`
  "!"表示不使用规则的消息，只显示选择的html及其内容
  "*"表示不隐藏消息容器

- `disblur、manul、async` 对应disblur、manul和async属性，设置为false否在前面加'!'

优先级：field选项 > 局部选项 > 全局选项