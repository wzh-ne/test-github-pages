<template>
  <div class="header">
    <div>
      <img src="../../src/assets/logo1.png" style="width: 178px;height: 46px;">
      <img src="../../src/assets/logo2.png" style="width: 199px;height: 46px;">
    </div>
    <div style="min-width: 600px;height: 40px;position: absolute;left: 380px">
      <el-menu
        mode="horizontal"
        style="height: 100%;"
      >
        <el-menu-item index="1">应用系统菜单入口</el-menu-item>
        <el-menu-item index="2">群众服务预约</el-menu-item>
        <el-menu-item index="3">常用功能</el-menu-item>
        <el-menu-item index="4">青年人才揭榜挂帅</el-menu-item>
        <el-menu-item index="5">优秀数据应用专区</el-menu-item>
        <el-menu-item index="6">员工数据分析</el-menu-item>
        <el-menu-item index="6">新闻管理</el-menu-item>
      </el-menu>
    </div>
    <div class="button" style="display: flex">
      <span>您好，您还没登录哦</span>
      <el-button type="primary">login</el-button>
    </div>
     <!-- <el-button>Default</el-button> -->
  </div>
</template>

<script>
// import ElementPlus from 'element-plus'
// import 'element-plus/dist/index.css'

export default {
  name: 'HelloWorld',
  props: {
    msg: String
  }
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.header{
  position: relative;
  display: flex;
  justify-content: space-between;
  /* background: red; */
  width: 100%;
  height: 50px;
  /* padding: 10px; */
}
.button{
  min-width: 210px;
  position: absolute;
  right: 10px;
}
</style>
