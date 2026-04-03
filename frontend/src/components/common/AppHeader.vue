<template>
  <div class="header">
    <div class="header-container">
      <!-- Logo区域 -->
      <div class="logo-section">
        <router-link to="/" class="logo-link">
          <div class="logo-icon">
            <i class="el-icon-s-shop"></i>
          </div>
          <div class="logo-text">
            <div class="logo-title">校园二手</div>
            <div class="logo-subtitle">闲置交易平台</div>
          </div>
        </router-link>
      </div>

      <!-- 搜索区域 -->
      <div class="search-section">
        <div class="search-wrapper">
          <el-input
              placeholder="搜索闲置物品..."
              v-model="searchValue"
              @keyup.enter.native="searchIdle"
              class="search-input"
              clearable
          >
            <i slot="prefix" class="el-icon-search search-icon"></i>
          </el-input>
          <el-button class="search-btn" @click="searchIdle">
            搜索
          </el-button>
        </div>
      </div>

      <!-- 操作按钮区域 -->
      <div class="action-section">
        <!-- 发布按钮 -->
        <el-button class="publish-btn" @click="toRelease">
          <i class="el-icon-plus"></i>
          <span>发布</span>
        </el-button>

        <!-- 消息按钮 -->
        <el-button class="message-btn" @click="toMessage">
          <i class="el-icon-chat-dot-round"></i>
          <span>消息</span>
        </el-button>

        <!-- 用户区域 -->
        <div class="user-section">
          <router-link v-if="!isLogin" to="/login" class="login-btn">
            <i class="el-icon-user"></i>
            <span>登录</span>
          </router-link>

          <el-dropdown v-else trigger="click" class="user-dropdown">
            <div class="user-profile">
              <el-avatar :size="36" :src="avatarValue?avatarValue:avatar" class="user-avatar"></el-avatar>
              <div class="user-info">
                <div class="user-name">{{nicknameValue?nicknameValue:nickname}}</div>

              </div>
              <i class="el-icon-arrow-down arrow-icon"></i>
            </div>

            <el-dropdown-menu slot="dropdown" class="dropdown-menu">
              <el-dropdown-item>
                <div @click="toMe" class="dropdown-item">
                  <i class="el-icon-user-solid"></i>
                  <span>个人中心</span>
                </div>
              </el-dropdown-item>
              <el-dropdown-item divided>
                <div @click="loginOut" class="dropdown-item logout">
                  <i class="el-icon-switch-button"></i>
                  <span>退出登录</span>
                </div>
              </el-dropdown-item>
            </el-dropdown-menu>
          </el-dropdown>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Header',
  props: ['searchInput','nicknameValue','avatarValue'],
  data() {
    return {
      searchValue: this.searchInput,
      nickname:'登录',
      avatar:'https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png',
      isLogin:false
    };
  },
  created(){
    if(! this.$globalData.userInfo.nickname){
      this.$api.getUserInfo().then(res=>{
        console.log('Header getUserInfo:',res);
        if(res.status_code===1){
          this.nickname=res.data.nickname;
          this.avatar=res.data.avatar;
          res.data.signInTime=res.data.signInTime.substring(0,10);
          this.$globalData.userInfo=res.data;
          this.isLogin=true;
        }
      })
    }else {
      this.nickname=this.$globalData.userInfo.nickname;
      this.avatar=this.$globalData.userInfo.avatar;
      this.isLogin=true;
    }
  },
  methods: {
    searchIdle() {
      if(this.searchValue && this.searchValue.trim() !== '') {
        if ('/search' !== this.$route.path) {
          this.$router.push({path: '/search', query: {searchValue: this.searchValue}});
        } else {
          this.$router.replace({path: '/search', query: {searchValue: this.searchValue}});
          this.$router.go(0);
        }
      } else {
        this.$message.warning('请输入搜索关键词');
      }
    },
    toMe() {
      if ('/me' !== this.$route.path) {
        this.$router.push({path: '/me'});
      }
    },
    toMessage(){
      if ('/message' !== this.$route.path) {
        this.$router.push({path: '/message'});
      }
    },
    toRelease(){
      if ('/release' !== this.$route.path) {
        this.$router.push({path: '/release'});
      }
    },
    loginOut(){
      this.$api.logout().then(res=>{
        if(res.status_code===1){
          this.$globalData.userInfo={};
          console.log("login out");
          this.$message.success('退出登录成功');
          if ('/index' === this.$route.path) {
            this.$router.go(0);
          }else {
            this.$router.push({path: '/index'});
          }
        }else {
          this.$message.error('网络或系统异常，退出登录失败！');
        }
      });
    }
  }
};
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 70px;
  background: #ffe60f;
  border-bottom: 1px solid #f0f2f5;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  z-index: 1000;
}

.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1200px;
  height: 100%;
  margin: 0 auto;
  padding: 0 24px;
}

/* Logo区域 */
.logo-section {
  flex-shrink: 0;
}

.logo-link {
  display: flex;
  align-items: center;
  text-decoration: none;
  color: inherit;
}

.logo-icon {
  width: 40px;
  height: 40px;
  background: #1890ff;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 12px;
}

.logo-icon i {
  font-size: 20px;
  color: #ffffff;
}

.logo-text {
  line-height: 1.2;
}

.logo-title {
  font-size: 18px;
  font-weight: 700;
  color: #1a1a1a;
}

.logo-subtitle {
  font-size: 12px;
  color: #e74c3c;
  font-weight: 400;
}

/* 搜索区域 */
.search-section {
  flex: 1;
  max-width: 500px;
  margin: 0 40px;
}

.search-wrapper {
  display: flex;
  align-items: center;
  background: #f8f9fa;
  border-radius: 12px;
  padding: 4px;
  border: 1px solid #e8e8e8;
  transition: all 0.3s ease;
}

.search-wrapper:focus-within {
  border-color: #1890ff;
  background: #ffffff;
  box-shadow: 0 0 0 2px rgba(24, 144, 255, 0.1);
}

.search-input {
  flex: 1;
  border: none;
  background: transparent;
}

.search-input >>> .el-input__inner {
  border: none;
  background: transparent;
  height: 36px;
  font-size: 14px;
}

.search-input >>> .el-input__inner:focus {
  border: none;
  box-shadow: none;
}

.search-icon {
  color: #999;
  margin-left: 8px;
}

.search-btn {
  height: 36px;
  padding: 0 20px;
  background: #ee7878;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.search-btn:hover {
  background: #40a9ff;
  transform: translateY(-1px);
}

/* 操作按钮区域 */
.action-section {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.publish-btn, .message-btn {
  height: 40px;
  padding: 0 16px;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 6px;
  transition: all 0.3s ease;
}

.publish-btn {
  background: #15ee65;
  color: #ffffff;
  border: none;
}

.publish-btn:hover {
  background: #0bea5d;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(24, 144, 255, 0.3);
}

.message-btn {
  background: #ffffff;
  color: #666;
  border: 1px solid #e8e8e8;
}

.message-btn:hover {
  color: #1890ff;
  border-color: #1890ff;
  transform: translateY(-1px);
}

/* 用户区域 */
.user-section {
  margin-left: 8px;
}

.login-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  background: #f8f9fa;
  color: #666;
  text-decoration: none;
  border-radius: 10px;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.login-btn:hover {
  background: #1890ff;
  color: #ffffff;
  transform: translateY(-1px);
}

.user-dropdown {
  cursor: pointer;
}

.user-profile {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  border-radius: 12px;
  transition: all 0.3s ease;
  border: 1px solid transparent;
}

.user-profile:hover {
  background: #f8f9fa;
}

.user-avatar {
  border: 2px solid #f0f2f5;
}

.user-info {
  text-align: left;
}

.user-name {
  font-size: 14px;
  font-weight: 600;
  color: #000408;
  line-height: 1.2;
}

.user-status {
  font-size: 12px;
  color: #52c41a;
  line-height: 1.2;
}

.arrow-icon {
  color: #999;
  font-size: 12px;
  transition: transform 0.3s ease;
}

.user-dropdown:hover .arrow-icon {
  transform: rotate(180deg);
}

/* 下拉菜单 */
.dropdown-menu {
  border-radius: 12px;
  border: 1px solid #f0f0f0;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  padding: 8px 0;
  min-width: 140px;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  font-size: 14px;
  color: #666;
  transition: all 0.2s ease;
  cursor: pointer;
}

.dropdown-item:hover {
  background: #f8f9fa;
  color: #1890ff;
}

.dropdown-item.logout {
  color: #ff4d4f;
}

.dropdown-item.logout:hover {
  color: #ff7875;
  background: #fff2f0;
}
</style>
