
element-form-create构建了一套完整的转换规则，会将schema内部的对象集合按照规则转换成与之对应的渲染函数，也因此非ElementUI的组件也可以使用本组件，只需遵循Vue.js组件的开发规范以及支持双向数据绑定即可。

同时组件内部没有引用任何的第三方组件，所以组件在代码压缩之前的体积也只有40kb。

比如:
``` javascript

import { AvatarUpload } from 'xxx'

let schema = [
  { node: 'el-input', label: '姓名', name: 'name', validate: { required: true }, props: { maxlength: 30 } },
  { node: 'el-select', label: '性别', name: 'gender', validate: { required: true, trigger: 'change' },
    children: [
      { node: 'el-option', props: { label: '男', value: 1 } },
      { node: 'el-option', props: { label: '女', value: 2 } }
    ]
  },
  { node: AvatarUpload, label: '头像', name: 'avatar' }
]
```

上述的代码等价于

``` html
<el-form-item prop="name" label="姓名" :rules="[{ required: true, message: '请输入姓名', trigger: 'blur' }]">
  <el-input v-model="form.name" :maxlength="30" placeholder="请输入姓名" />
</el-form-item>
<el-form-item prop="gender" label="性别" :rules="[{ required: true, message: '请选择性别', trigger: 'change' }]">
  <el-select v-model="form.gender" placeholder="请选择性别">
    <el-option label="男" :value="1" />
    <el-option label="女" :value="2" />
  </el-select>
</el-form-item>
<el-form-item prop="avatar" label="头像">
  <avatar-upload v-model="form.avatar" />
</el-form-item>
```

### 基础表单

- node 虚拟DOM节点，支持全局注册以及局部引用的组件
- name 将于form表单项值已有的字段值进行双向数据绑定
- props 设置组件的属性
- children 设置组件的子级

``` javascript
<template>
  <form-create v-model="form" :schema="schema" @submit="handleSubmit" />
</template>
<script>
  import { Input } from 'element-ui'
  export default {
    data() {
      return {
        form: {},
        schema: [
          { node: Input, label: '姓名', name: 'name' },
          { node: 'el-select', label: '性别', name: 'gender',
            children: [
              { node: 'el-option', props: { label: '男', value: 1 } },
              { node: 'el-option', props: { label: '女', value: 2 } }
            ]
          }
        ]
      }
    },
    methods: {
      handleSubmit(form) {
        console.log(form)
      }
    }
  }
</script>

```
效果预览：

![基础表单](https://ae01.alicdn.com/kf/H220a086defc048f2aa3086fba5bb49dbk.jpg)

### 预览表单

- mode 表单模式，默认为submit，search对应行内表单，preview不展示底部按钮
- value 设置表单项默认值，需配合name字段使用
- children 设置组件的子级，除了数组还支持基本数据类型，也可以是工厂函数

组件会与v-model中的值进行绑定，只需要预览时可直接通过name获取对应的值，但是name不支持嵌套对象值的获取。如有类似需求，可以通过children的工厂函数自行获取。

``` javascript
<template>
  <form-create mode="preview" v-model="form" :schema="schema" />
</template>
<script>
  export default {
    data() {
      return {
        form: {
          name: '张三',
          gender: 1
        },
        schema: [
          { label: '姓名', name: 'name' },
          { label: '性别', children: ({ form }) => form.gender === 1 ? '男' : '女' },
          { label: '采集点', name: 'point', value: 'xxx照相馆' },
          { label: '采集时间', children: '2020-05-07 15:23:59' }
        ]
      }
    }
  }
</script>
```

效果预览：

![预览表单](https://ae01.alicdn.com/kf/H2adc1c3764bc4ea4b1752427de9a57ffC.jpg)

### 表单验证

- validate 表单验证对象集合，由required/type/min/max/trigger组成，具体值与async-validator相同。
- message 表单验证错误提醒，由required/type/min/max/range组成，range是min与max同时生效的错误提醒字段

validate中的trigger有blur和change两个值，默认为blur，组件基于此字段判断组件是输入还是选择，因此选择类的组件请额外设置`validate: { trigger: 'change' }`

``` javascript
<template>
  <form-create v-model="form" :schema="schema" @submit="handleSubmit" />
</template>
<script>
  export default {
    data() {
      return {
        form: {},
        schema: [
          { node: 'el-input', label: '姓名', name: 'name',
            validate: { required: true, type: 'string', min: 2, max: 30, trigger: 'blur' },
            message: { required: '姓名不能为空' }
          },
          { node: 'el-select', label: '性别', name: 'gender',
            validate: { required: true, type: 'number', trigger: 'change' },
            children: [
              { node: 'el-option', props: { label: '男', value: 1 } },
              { node: 'el-option', props: { label: '女', value: 2 } }
            ]
          }
        ]
      }
    },
    methods: {
      handleSubmit(form) {
        console.log(form)
      }
    }
  }
</script>

```
效果预览：

![表单验证](https://ae01.alicdn.com/kf/Hf8e34989a8614fefbc1098c55f92cc2ab.jpg)

### 表单联动

element-form-create针对除了会引起页面重新渲染的字段以外，比如node/name/multiple/itemMultiple等，都提供了以工厂函数调用的形式，用以实现表单联动。

- isShow 效果同v-if
- methods 组件的方法，可获取组件内部向上emit的值，同时element-form-create对组件方法进行了改写，可在对象中获取到form表单值集合和修改

``` javascript
<template>
  <form-create v-model="form" :schema="schema" @submit="handleSubmit" />
</template>
<script>
  export default {
    data() {
      return {
        form: {},
        schema: [
          { node: 'el-input', label: '姓名', name: 'name',
            validate: { required: true, type: 'string', min: 2, max: 30, trigger: 'blur' },
            message: { required: '姓名不能为空' }
          },
          { node: 'el-select', label: '性别', name: 'gender',
            validate: { required: true, type: 'number', trigger: 'change' },
            children: [
              { node: 'el-option', props: { label: '男', value: 1 } },
              { node: 'el-option', props: { label: '女', value: 2 } }
            ],
            methods: {
              change: ({ form, value }) => {
                value === 1 ? form.married = null : null
              }
            }
          },
          { isShow: ({ form }) => form.gender === 2,
            node: 'el-select', label: '婚姻状况', name: 'married',
            validate: { required: true, type: 'number', trigger: 'change' },
            props: { clearable: true },
            children: [
              { node: 'el-option', props: { label: '已婚', value: 1 } },
              { node: 'el-option', props: { label: '未婚', value: 0 } }
            ]
          }
        ]
      }
    },
    methods: {
      handleSubmit(form) {
        console.log(form)
      }
    }
  }
</script>
```

### 嵌套表单

- itemMultiple 是否为嵌套表单，开启后会遍历children中的节点
- children 组件的子级，当children为工厂函数时，支持异步加载数据
- methods 组件的方法

``` javascript
<template>
  <form-create v-model="form" :schema="schema" @submit="handleSubmit" />
</template>
<script>
  export default {
    data() {
      return {
        form: {},

        list: [],

        schema: [
          { node: 'el-input', label: '姓名', name: 'name',
            validate: { required: true, type: 'string', min: 2, max: 30, trigger: 'blur' },
            message: { required: '姓名不能为空' }
          },
          { node: 'el-select', label: '性别', name: 'gender',
            validate: { required: true, type: 'number', trigger: 'change' },
            children: [
              { node: 'el-option', props: { label: '男', value: 1 } },
              { node: 'el-option', props: { label: '女', value: 2 } }
            ],
            methods: {
              change: ({ form, value }) => {
                value === 1 ? form.married = null : null
              }
            }
          },
          { isShow: ({ form }) => form.gender === 2,
            node: 'el-select', label: '婚姻状况', name: 'married',
            validate: { required: true, type: 'number', trigger: 'change' },
            props: { clearable: true },
            children: [
              { node: 'el-option', props: { label: '已婚', value: 1 } },
              { node: 'el-option', props: { label: '未婚', value: 0 } }
            ]
          },
          { itemMultiple: true, label: '职务信息', children: [
            { node: 'el-select', label: '所在部门', name: 'department',
              validate: { required: true, type: 'number', trigger: 'change' },
              children: () => this.list.map((i) => ({ node: 'el-option', props: { label: i.label, value: i.value } })),
              methods: {
                focus: () => {
                  if( this.list.length > 0 ) return false
                  setTimeout(() => {
                    this.list = [
                      { label: '研发部', value: 1 },
                      { label: '市场部', value: 2 },
                      { label: '管理处', value: 3 }
                    ]
                  }, 500)
                }
              }
            },
            { node: 'el-date-picker', label: '入职时间', name: 'hiredate',
              validate: { required: true, trigger: 'change' },
              props: {
                type: 'date',
                valueFormat: 'yyyy-MM-dd',
                pickerOptions: {
                  disabledDate: (time) => time.getTime() > Date.now()
                }
              }
            }
          ] }
        ]
      }
    },
    methods: {
      handleSubmit(form) {
        console.log(form)
      }
    }
  }
</script>
```

效果预览：

![嵌套表单](https://ae01.alicdn.com/kf/H41af516f10684748a8be9bbe056487ffs.jpg)