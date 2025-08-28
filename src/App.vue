<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png" />
    <HelloWorld msg="Welcome to Your Vue.js App" />
  </div>
</template>

<script>
import HelloWorld from "./components/HelloWorld.vue";

const log = (logStr) => {
  return function (target, methodName, descriptor) {
    // 保留原始方法引用
    const originalMethod = descriptor.value;

    // 重写方法
    descriptor.value = async function (...args) {
      console.log(logStr);
      originalMethod.apply(this, args);
    };

    return descriptor;
  };
};

export default {
  name: "App",
  components: {
    HelloWorld,
  },

  @log("mounted")
  mounted() {
    this.init();
  },

  methods: {
    @log("init")
    init() {},
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
