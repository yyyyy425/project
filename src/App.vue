<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'
const tableList = ref([])
onMounted(async () => {
  const response = await axios.get('/tableData.json')
  tableList.value = response.data.data
})
</script>
//方法一 Element Plus
<template>
  <el-row>
    <el-col :span="12" :offset="6">
      <!-- 方法一 -->
      <div>
        <el-table :data="tableList" style="width: 100%">
          <el-table-column prop="id" label="序号" width="180" />
          <el-table-column prop="title" label="题目" width="180" />
          <el-table-column prop="describe" label="描述" width="180" />
          <!-- <el-table-column prop="statue" label="状态" width="180" /> -->
          <el-table-column label="描述">
            <template #default="scope">
              <el-tag
                :type="scope.row.statue === '未选' ? 'danger' : 'success'"
                disable-transitions
              >
                {{ scope.row.statue }}
              </el-tag>
            </template>
          </el-table-column>
        </el-table>
      </div>
      <!-- 方法二 -->
      <!-- <div>
    <table>
      <tr>
        <th>序号</th>
        <th>题目</th>
        <th>描述</th>
        <th>状态</th>
      </tr>
      <tr v-for="item in tableList" :key="item.id">
        <th>{{ item.id }}</th>
        <th>{{ item.title }}</th>
        <th>{{ item.describe }}</th>
        <th>{{ item.statue }}</th>
      </tr>
    </table>
  </div> -->
    </el-col>
  </el-row>
</template>

<style scoped>
table {
  border: none;
  display: block;
  margin: 10px;
  font-size: 16px;
  color: grey;
  th,
  td {
    width: 180px;
  }
}
</style>
