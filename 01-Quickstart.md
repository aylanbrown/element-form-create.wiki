
### 安装

```
// npm
npm install element-form-create -save

// yarn
yarn add element-form-create
```

### 引入

1、 ElementUI全局引用并注册
```
import Vue from 'vue'
import App from './App.vue'
import ElementUI from 'element-ui'
import FormCreate from 'element-form-create'

import 'element-ui/lib/theme-chalk/index.css'

// 先引入并注册ElementUI
Vue.use(ElementUI)

// 在ElementUI之后引入
Vue.use(FormCreate)


new Vue({
  render: h => h(App),
}).$mount('#app')
```

2、 ElementUI局部引用未注册
```
import Vue from 'vue'
import App from './App.vue'
import { Form, FormItem } from 'element-ui'
import FormCreate from 'element-form-create'

import 'element-ui/lib/theme-chalk/index.css'

// 通过第二个参数设置相关的组件参数
const opts = {
  form: Form,
  size: 'small',
  formItem: FormItem
}

Vue.use(FormCreate, opts)


new Vue({
  render: h => h(App),
}).$mount('#app')
```

3、 ElementUI局部引用并注册
```
import Vue from 'vue'
import App from './App.vue'
import { Form, FormItem } from 'element-ui'
import FormCreate from 'element-form-create'

import 'element-ui/lib/theme-chalk/index.css'

// 注册别名
// 如果组件名为el-form和el-form-item，则可以无需再设置参数
Vue.component('AForm', Form)
Vue.component('AFormItem', FormItem)

// 通过第二个参数设置相关的组件别名
const opts = {
  form: 'a-form', // 默认为: el-form
  size: 'small',
  formItem: 'a-form-item' // 默认: el-form-item
}

Vue.use(FormCreate, opts)


new Vue({
  render: h => h(App),
}).$mount('#app')
```

4、 局部引用。

局部引用组件时，ElementUI的Form和FormItem必须全局引用，并注册为名为el-form和el-form-item的组件。
```
<template>
  <form-create v-model="form" :schema="schema" />
</template>
<script>

  import { Form } from 'element-form-create'

  export default {
    data() {
        return {
            form: {},
            schema: []
        }
    },
    components: {
        FormCreate: Form
    }
  }
</script>
```