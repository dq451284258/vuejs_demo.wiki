## vuejs学习小结

- 操作指令
- 过渡效果
- 条件渲染
- 组件component
- 路由

### 便捷的操作指令
  
- vuejs的操作指令避免了直接操作demo。<br/>

  例如：`<img v-bind:src="imageSrc">`，该指令`v-bind`给img绑定一个`src`的属性；<br/>

  `v-bind:class="{active:leftcontent.active}"`，该实例很方便的控制class的name；<br/>

  `@click="modal(child.click)"`该指令`v-on:click`中同样可以添加动态的参数。<br/>
  
  其中`v-on`指令在实际应用中较为常见，用于监听事件，表达式可以是一个方法的名字或一个内联语句。
```
<script>
var modal = new Vue({
    el: '#modal',
    data: {
	showModalCheck: false,
    },
    methods:{
        open:function(){
            this.showModalCheck = true;
        }
    }
})
</script> 
<div id="modal">
    <button type='button' v-on:click="showModalCheck = true"></button>
    <button type='button' v-on:click="open()"></button>
</div>
```
  `v-on`指令可以绑定自定义事件，例如在组件中`<modal_template @open="showModalCheck = true"></modal_template>`，自定义事件`open`可以在模板中用`$emit()`方法接收自定义的事件：
```
<div id="modal">
    <modal_template v-if='showModalCheck' @close="showModalCheck = false" @open="showModalCheck = true"></modal_template>
</div>
<script type="text/template" id="modal_template">
    <transition name="modal">
	<div class="modal-mask" @click="$emit('close')">
		<div class="modal-wrapper">
			<div class="modal-container" @click.stop="$emit('open')">
				this is text			
			</div>
		</div>
	</div>
    </transition>
</script>
```
### 比较全面的过渡效果

- Vue 提供了 `transition` 的封装组件，多用于条件渲染、控制展示、动态组件的时候。
官网实例：[transition](https://cn.vuejs.org/v2/guide/transitions.html)
```
<div id="demo">
  <button v-on:click="show = !show">
    Toggle
  </button>
  <transition name="fade">
    <p v-if="show">hello</p>
  </transition>
</div>
new Vue({
  el: '#demo',
  data: {
    show: true
  }
})
```
```
.fade-enter-active, .fade-leave-active {
  transition: opacity .5s
}
.fade-enter, .fade-leave-to /* .fade-leave-active in <2.1.8 */ {
  opacity: 0
}
```
- 共有6个状态类名：`v-enter`、`v-enter-active`、`v-enter-to`、`v-leave`、`v-leave-active`、`v-leave-to`。
这6个类名分别控制过渡过程中的6中状态，可以自定义css样式，实现不同的状态效果，具体过程：
![](https://cn.vuejs.org/images/transition.png)
- 对于这些在 `enter/leave` 过渡中切换的类名，`v-` 是这些类名的前缀。使用 `<transition name="my-transition">` 可以重置前缀，比如 `v-enter` 替换为`my-transition-enter`。

### 条件渲染

- `v-if`
`v-if` 是“真正的”条件渲染，因为它会确保在切换过程中条件块内的事件监听器和子组件适当地被销毁和重建。
```
<template v-if="ok">
  <h1>Title</h1>
  <p>Paragraph 1</p>
  <p>Paragraph 2</p>
</template>
```
当ok的值为true的时候，`template`才会生成，反之不会生成

- `v-show`
不管初始条件是什么，元素总是会被渲染，并且只是简单地基于 CSS 进行切换。
```
<h1 v-show="ok">Hello!</h1>
```
不管ok的值是否为true，元素都会存在，只是当true时才会被显示。

- `v-if`与`v-for`
当 `v-if` 与 `v-for` 一起使用时，`v-for` 具有比 `v-if` 更高的优先级。

### component的使用

- 全局component
```
Vue.component('proj_ul', {
    template: '#proj_ul',
    props: {
	projs: Array,
    }
});
```
```
<script type="text/template" id="proj_ul"></script>
```
- 实例自己的component
```
var modal = new Vue({
	el: '#modal',
	data: {
		showModalCheck: false,
	},

	methods: {
		open: function() {
			this.showModalCheck = true;
		},
		close: function() {
			this.showModalCheck = false;
		},
	},

	components: {
		'modal_template': {
			props: [],
			template: '#modal_template'
		},
	}

});
```
### 路由

- 构建简单的demo
```
<div class="test-body" id="app-nav">
	<div class="test-nav">
		<div>
			<ul>
				<li>
					<router-link to='/home'>项目</router-link>
				</li>
				<li>
					<router-link to='/pageone'>设计师</router-link>
				</li>
				<li>
					<router-link to='/pagetwo'>个人</router-link>
				</li>
			</ul>
		</div>
	</div>
	<div class="test-content">
		<router-view></router-view>
	</div>
</div>
```
    `<router-link></router-link>`可以生成`<a></a>`标签，`to=`生成`<a>`标签的href属性；`<router-view></router-view>`生成组件的内容。

- 创建组件
```
                        var one = {
				data() {
					return {
						loading: false,
						users: [],
					}
				},
				created() {
					this.loading = true;
					this.create_proj_form();
				},
				watch: {
					'$route.params.pageSlug' () {
						this.create_proj_form();
					}
				},
				methods: {
					create_proj_form: function() {
						var _this = this;
						$.ajax({
							type: "get",
							url: "http://www.vdspace.cn/vdg/app_api.php?mobile_action=appapi_designer_list&model=designerku",
							async: true,
							success: function(res, status) {
								if(res.code == '200') {
									truedata = res.data.USERS;
									var usersid = [];
									for(var k = 0; k < 10000; k++) {
										if(truedata[k] && k == truedata[k].ID) {
											usersid.push({
												id: k,
												name: truedata[k].NAME,
											})
										}
									}
									var users = [];
									for(var i = 0; i < usersid.length; i++) {
										users.push({
											name: usersid[i] ? usersid[i].name : '',
											id: usersid[i] ? '/pageone/' + usersid[i].id : '',
										})
									}
									_this.users = users;
									_this.loading = false;
								} else {
									console.log(data.message);
								}
							},
							error: function(status, data) {
								console.log(data);
							}
						});
					}
				},
				template: "<div class='project_form'>" +
					"<div v-if='loading'>loading...</div>" +
					"<ul v-else>" +
					"<li v-for='user in users'><router-link :to='user.id'>{{ user.name }}</router-link></li>" +
					"</ul>" +
					"</div>",
			};
```
- 定义路由
```
                        var router = new VueRouter({
				mode: 'hash',
				routes: [{
					path: '/home',
					component: Home,
				}, {
					path: '/pageone',
					component: one
				}, {
					path: '/pagetwo',
					component: two
				}, {
					path: '*',
					component: Home
				}, {
					path: '/home/:id',
					component: three
				}, {
					path: '/pageone/:id',
					component: four
				}],
				linkActiveClass: 'active',
			});
```
- 挂载实例
```
var app = new Vue({
	router,
}).$mount('#app-nav');
```