## vuejs学习小结

- 操作指令
- 过渡效果
- 条件渲染
- 生命周期钩子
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

- 共有6个状态类名：`v-enter`、`v-enter-active`、`v-enter-to`、`v-leave`、`v-leave-active`、`v-leave-to`。