<template>
  <!-- 主体区域 -->
  <section id="app">
    <TodoHeader @add='addTodo'></TodoHeader>
    <TodoMain :list="list" @del='delTodo'></TodoMain>
    <TodoFooter :list="list" @clear='clearTodo'></TodoFooter>
  </section>
</template>

<script>
import TodoHeader from './components/TodoHeader.vue';
import TodoMain from './components/TodoMain.vue';
import TodoFooter from './components/TodoFooter.vue';
export default {
  data () {
    return {
        list:[
          {id:1,text:'篮球'},
          {id:2,text:'足球'},
          {id:3,text:'乒乓球'}

        ]
    }
  },
  components:{
    TodoHeader,TodoMain,TodoFooter
  },
      methods:{
        addTodo(text){
            this.list.unshift(
                {
                    id:+new Date(),
                    text:text
                }
            )
        },
        delTodo(id){
          this.list=this.list.filter((item)=>item.id!==id)
        },
        clearTodo(){
          this.list=[]
        }
    }
}
</script>

<style>

</style>
