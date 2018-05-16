Welcome to the test wiki!
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    <h2>Essential Links</h2>
    <ul>
<span>yuanliad</span>
<span>Yak4whx#</span>
<span>yuanliad@isoftstone.com</span>
<span>dhy%ck6F</span>
      <li v-for="item in list"  v-bind:class="{ active: item.isActive }" @click="change(item,index)">{{item.text}}</li>
    </ul>
  </div>
</template>

<script>



  export default {
  name: 'HelloWorld',
  data () {
    return {
      list:[
        {text:1,isActive:false},
        {text:2,isActive:false},
        {text:3,isActive:false},
        {text:4,isActive:false},
        {text:5,isActive:false}
      ],
      isActive:true,
      msg: 'Welcome to Your Vue.js App'
    }
  },
    methods:{
      change(item,index){
        console.log(index);
        this.list[2].isActive = true;
        item.isActive = true;
      }
    }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h1, h2 {
  font-weight: normal;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
  .active{color:#42b983}
</style>




var  flag = window.sessionStorage.getItem("flag");
    console.log(flag);
    if(!flag){
        setTimeout(function(){
            window.location.reload()
        },1000);
        window.sessionStorage.setItem("flag","true");
    }
