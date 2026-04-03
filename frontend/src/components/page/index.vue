<template>
  <div>
    <app-head></app-head>
    <app-body>
      <div style="min-height: 85vh;">
        <!-- 页面标题和介绍 -->
        <div class="page-header">
          <div class="header-content">
            <h1 class="page-title">校园二手闲置交易平台</h1>
            <p class="page-description">让闲置物品找到新主人，创造绿色校园生活</p>
          </div>
        </div>

        <!-- 分类标签 -->
        <div class="category-section">
          <div class="category-tabs">
            <div v-for="tab in tabs" :key="tab.name" :class="['tab-item', { active: labelName === tab.name }]"
              @click="switchTab(tab.name)">
              <i :class="tab.icon"></i>
              <span>{{ tab.label }}</span>
            </div>
          </div>
        </div>

        <!-- 商品卡片列表 -->
        <div class="items-container">
          <div class="items-grid">
            <div class="item-card" v-for="(idle, index) in idleList" :key="index" @click="toDetails(idle)">
              <div class="item-image-container">
                <el-image class="item-image" :src="idle.imgUrl" fit="cover">
                  <div slot="error" class="image-slot">
                    <i class="el-icon-picture-outline"></i>
                    <span>暂无图片</span>
                  </div>
                </el-image>
                <div class="item-tag" v-if="getItemCategory(idle.idleLabel)">
                  {{ getItemCategory(idle.idleLabel) }}
                </div>
                <div class="item-price-tag" v-show="idle.idlePrice !== 0">
                  ¥{{ idle.idlePrice }}
                </div>
              </div>

              <div class="item-content">
                <h3 class="item-title">{{ idle.idleName }}</h3>
                <div class="item-info">
                  <div class="item-location">
                    <i class="el-icon-location"></i>
                    <span>{{ idle.idlePlace }}</span>
                  </div>
                  <div class="item-time">
                    <i class="el-icon-time"></i>
                    <span>{{ idle.timeStr }}</span>
                  </div>
                </div>

                <div class="user-section">
                  <el-avatar :size="28" :src="idle.user.avatar" class="user-avatar"></el-avatar>
                  <div class="user-details">
                    <div class="user-nickname">{{ idle.user.nickname }}</div>

                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 空状态 -->
          <div v-if="idleList.length === 0" class="empty-state">
            <div class="empty-icon-wrapper">
              <i class="el-icon-shopping-bag-1"></i>
            </div>
            <p class="empty-text">暂无商品信息</p>
            <p class="empty-desc">成为第一个发布闲置物品的人吧</p>
          </div>
        </div>

        <!-- 分页 -->
        <div class="pagination-container" v-if="idleList.length > 0">
          <el-pagination @current-change="handleCurrentChange" :current-page.sync="currentPage" :page-size="9"
            layout="prev, pager, next" :total="totalItem">
          </el-pagination>
        </div>
      </div>
      <app-foot></app-foot>
    </app-body>
  </div>
</template>

<script>
import AppHead from '../common/AppHeader.vue';
import AppBody from '../common/AppPageBody.vue'
import AppFoot from '../common/AppFoot.vue'

export default {
  name: "index",
  components: {
    AppHead,
    AppBody,
    AppFoot
  },
  data() {
    return {
      labelName: '0',
      idleList: [],
      currentPage: 1,
      totalItem: 1,
      categories: {
        '1': '数码科技',
        '2': '生活用品',
        '3': '运动相关',
        '4': '图书笔记',
        '5': '公告'
      },
      tabs: [
        { name: '0', label: '全部', icon: 'el-icon-s-grid' },
        { name: '1', label: '数码科技', icon: 'el-icon-mobile-phone' },
        { name: '2', label: '生活用品', icon: 'el-icon-toilet-paper' },
        { name: '3', label: '运动相关', icon: 'el-icon-basketball' },
        { name: '4', label: '图书笔记', icon: 'el-icon-notebook-2' },
        { name: '5', label: '公告展示', icon: 'el-icon-bell' }
      ]
    };
  },
  created() {
    this.findIdleTiem(1)
  },
  watch: {
    $route(to, from) {
      this.labelName = to.query.labelName;
      let val = parseInt(to.query.page) ? parseInt(to.query.page) : 1;
      this.currentPage = parseInt(to.query.page) ? parseInt(to.query.page) : 1;
      this.findIdleTiem(val);
    }
  },
  methods: {
    switchTab(tabName) {
      this.labelName = tabName;
      this.$router.replace({ query: { page: 1, labelName: this.labelName } });
    },
    findIdleTiem(page) {
      const loading = this.$loading({
        lock: true,
        text: '加载数据中',
        spinner: 'el-icon-loading',
        background: 'rgba(0, 0, 0, 0.7)'
      });
      if (this.labelName > 0) {
        this.$api.findIdleTiemByLable({
          idleLabel: this.labelName,
          page: page,
          nums: 9
        }).then(res => {
          console.log(res);
          let list = res.data.list;
          for (let i = 0; i < list.length; i++) {
            list[i].timeStr = list[i].releaseTime.substring(0, 10) + " " + list[i].releaseTime.substring(11, 19);
            let pictureList = JSON.parse(list[i].pictureList);
            list[i].imgUrl = pictureList.length > 0 ? pictureList[0] : '';
          }
          this.idleList = list;
          this.totalItem = res.data.count;
          console.log(this.totalItem);
        }).catch(e => {
          console.log(e)
          this.$message.error('获取数据失败，请稍后重试');
        }).finally(() => {
          loading.close();
        })
      } else {
        this.$api.findIdleTiem({
          page: page,
          nums: 9
        }).then(res => {
          console.log(res);
          let list = res.data.list;
          for (let i = 0; i < list.length; i++) {
            list[i].timeStr = list[i].releaseTime.substring(0, 10) + " " + list[i].releaseTime.substring(11, 19);
            let pictureList = JSON.parse(list[i].pictureList);
            list[i].imgUrl = pictureList.length > 0 ? pictureList[0] : '';
          }
          this.idleList = list;
          this.totalItem = res.data.count;
          console.log(this.totalItem);
        }).catch(e => {
          console.log(e)
          this.$message.error('获取数据失败，请稍后重试');
        }).finally(() => {
          loading.close();
        })
      }
    },
    handleClick(tab, event) {
      console.log(this.labelName);
      this.$router.replace({ query: { page: 1, labelName: this.labelName } });
    },
    handleCurrentChange(val) {
      console.log(`当前页: ${val}`);
      this.$router.replace({ query: { page: val, labelName: this.labelName } });
    },
    toDetails(idle) {
      this.$router.push({ path: '/details', query: { id: idle.id } });
    },
    getItemCategory(label) {
      return this.categories[label] || '';
    }
  }
}
</script>

<style scoped>
.page-header {
  padding: 50px 20px;
  margin: 0 20px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  position: relative;
  overflow: hidden;
}

.page-header::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.1) 0%, rgba(255, 255, 255, 0) 60%);
  transform: rotate(30deg);
}

.header-content {
  position: relative;
  z-index: 1;
  max-width: 700px;
  margin: 0 auto;
}

.page-title {
  font-size: 36px;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 16px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

.page-description {
  font-size: 18px;
  color: rgba(255, 255, 255, 0.85);
  margin: 0;
  line-height: 1.6;
}

.category-section {
  padding: 0 20px 30px;
  background: #ffffff;
}

.category-tabs {
  display: flex;
  justify-content: center;
  gap: 8px;
  flex-wrap: wrap;
  max-width: 800px;
  margin: 0 auto;
}

.tab-item {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  border-radius: 25px;
  background: #f8f9fa;
  color: #666;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.tab-item:hover {
  background: #e9ecef;
  color: #333;
}

.tab-item.active {
  background: #1890ff;
  color: #ffffff;
  box-shadow: 0 2px 8px rgba(24, 144, 255, 0.2);
}

.tab-item i {
  margin-right: 6px;
  font-size: 16px;
}

.items-container {
  padding: 0 20px 40px;
  background: #f8f9fa;
  min-height: 500px;
}

.items-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
  max-width: 1200px;
  margin: 0 auto;
  min-height: 400px;
  /* Add this line to prevent layout shift */
}

.item-card {
  background: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
  cursor: pointer;
  border: 1px solid #f0f0f0;
}

.item-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
  border-color: #e0e0e0;
}

.item-image-container {
  position: relative;
  height: 200px;
  overflow: hidden;
  background: #f8f9fa;
}

.item-image {
  width: 100%;
  height: 100%;
  transition: transform 0.3s ease;
}

.item-card:hover .item-image {
  transform: scale(1.05);
}

.item-tag {
  position: absolute;
  top: 12px;
  left: 12px;
  background: rgba(255, 255, 255, 0.95);
  color: #1890ff;
  padding: 4px 12px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 600;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(24, 144, 255, 0.1);
}

.item-price-tag {
  position: absolute;
  bottom: 12px;
  left: 12px;
  background: #ff4d4f;
  color: #ffffff;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 16px;
  font-weight: 700;
}

.item-content {
  padding: 20px;
}

.item-title {
  font-size: 16px;
  font-weight: 600;
  color: #1a1a1a;
  margin: 0 0 16px;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.item-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;
}

.item-location,
.item-time {
  display: flex;
  align-items: center;
  font-size: 13px;
  color: #666;
}

.item-location i,
.item-time i {
  margin-right: 6px;
  color: #999;
}

.user-section {
  display: flex;
  align-items: center;
  padding-top: 16px;
  border-top: 1px solid #f0f0f0;
}

.user-avatar {
  border: 2px solid #f0f0f0;
}

.user-details {
  margin-left: 12px;
  flex: 1;
}

.user-nickname {
  font-size: 14px;
  font-weight: 600;
  color: #333;
  margin-bottom: 2px;
}

.user-status {
  font-size: 12px;
  color: #52c41a;
}

.pagination-container {
  display: flex;
  justify-content: center;
  padding: 40px 0 20px;
  background: #f8f9fa;
}

.image-slot {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  background: #f8f9fa;
  color: #bfbfbf;
  font-size: 14px;
}

.image-slot i {
  font-size: 32px;
  margin-bottom: 8px;
  opacity: 0.5;
}

.empty-state {
  text-align: center;
  padding: 80px 20px;
  background: #ffffff;
  border-radius: 16px;
  margin: 20px auto;
  max-width: 400px;
}

.empty-icon-wrapper {
  width: 80px;
  height: 80px;
  background: #f8f9fa;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 24px;
}

.empty-icon-wrapper i {
  font-size: 36px;
  color: #bfbfbf;
}

.empty-text {
  font-size: 18px;
  font-weight: 600;
  color: #333;
  margin-bottom: 8px;
}

.empty-desc {
  font-size: 14px;
  color: #666;
  line-height: 1.5;
}
</style>
