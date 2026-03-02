<script setup>
import { ref, onMounted } from 'vue';
import { queryAllApi, addApi, queryByIdApi, updateApi,deleteByIdApi } from '@/api/dept'
import { ElMessage,ElMessageBox } from 'element-plus'
// import { de } from 'element-plus/es/locale/index.mjs';

//钩子函数
onMounted(() => {
  search();
})
//查询
const search = async () => {
  // const result = await axios.get('https://m1.apifoxmock.com/m1/7611809-7350660-default/depts');
  // if(result.data.code ==1){
  //   deptList.value = result.data.data;
  // }

  const result = await queryAllApi();
  if (result.code == 1) {
    deptList.value = result.data;
  }
}
const deptList = ref([])


//dialog对话框
const dialogFormVisible = ref(false)
const dept = ref({ name: '' })
const formTitle = ref('')

//新增部门
const addDept = () => {
  dialogFormVisible.value = true
  formTitle.value = '新增部门'
  dept.value = { name: '' }
  // 清空表单数据
  if (deptFormRef.value) {
    deptFormRef.value.resetFields();
  }
}
//保存
const save = async () => {
  //表单验证
  if (!deptFormRef.value) return;
  deptFormRef.value.validate(async (valid) => {
    if (valid) {
      let result;
      if (dept.value.id) {//修改
        result = await updateApi(dept.value);
      } else {//新增
        result = await addApi(dept.value);
      }
      if (result.code == 1) {//成功
        //提示信息
        ElMessage.success('保存成功')
        //关闭对话框
        dialogFormVisible.value = false
        //刷新数据
        search()
      } else {//失败
        ElMessage.error('保存失败')
      }
    } else { ElMessage.error('表单校验失败！') }

  })



}

//表单验证
const rules = ref({
  name: [
    { required: true, message: '部门名称不能为空', trigger: 'blur' },
    { min: 2, max: 10, message: '部门名称长度应在2-10位', trigger: 'blur' },
  ]
})
const deptFormRef = ref();

//编辑部门
const edit = async (id) => {
  //查询部门信息
  formTitle.value = '编辑部门'
  // 清空表单数据
  if (deptFormRef.value) {
    deptFormRef.value.resetFields();
  }
  const result = await queryByIdApi(id);
  if (result.code) {
    dialogFormVisible.value = true;
    dept.value = result.data;
  }
}

//删除部门
const delById = async (id) => {
  //弹出确认框
  ElMessageBox.confirm(
    '您确认删除该部门吗?',
    '提示',
    {
      confirmButtonText: '确认',
      cancelButtonText: '取消',
      type: 'warning',
    }
  )
    .then(async() => {//确定
      const result = await deleteByIdApi(id);
      if(result.code){
        ElMessage.success('删除成功')
        search();
      }else{//失败
        ElMessage.error(result.message)
      }
    })
    .catch(() => {//取消
      ElMessage.info('已取消删除')
    })
}
</script>

<template>
  <h1>部门管理</h1>
  <!-- 按钮 -->
  <div class="container">
    <el-button type="primary" @click="addDept" round>+ 新增部门</el-button>
  </div>
  <!-- 表格 -->
  <div class="container">
    <el-table :data="deptList" border style="width: 100%">
      <el-table-column type="index" label="序号" width="100" align="center" />
      <el-table-column prop="name" label="部门名称" width="260" align="center" />
      <el-table-column prop="updateTime" label="最后操作时间" width="300" align="center" />
      <el-table-column label="操作" align="center">
        <template #default="scope">
          <el-button type="primary" size="small" @click="edit(scope.row.id)" round><el-icon>
              <EditPen />
            </el-icon> 编辑 </el-button>
          <el-button type="danger" size="small" @click="delById(scope.row.id)" round><el-icon>
              <Delete />
            </el-icon> 删除 </el-button>
        </template>
      </el-table-column>
    </el-table>
  </div>

  <!-- Dialog对话框 -->
  <el-dialog v-model="dialogFormVisible" :title="formTitle" width="500">
    <el-form :model="dept" :rules="rules" ref="deptFormRef">
      <el-form-item label="部门名称" label-width="80px" prop="name">
        <el-input v-model="dept.name" />
      </el-form-item>
    </el-form>
    <template #footer>
      <div class="dialog-footer">
        <el-button @click="dialogFormVisible = false">取消</el-button>
        <el-button type="primary" @click="save">确定</el-button>
      </div>
    </template>
  </el-dialog>
</template>

<style scoped>
.container {
  margin: 10px 0px;
}
</style>
