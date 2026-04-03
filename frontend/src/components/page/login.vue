<template>
  <div class="login-container">
    <!-- 登录卡片 -->
    <div class="login-card">
      <!-- 左侧欢迎区域 -->
      <div class="welcome-section">
        <div class="welcome-content">
          <div class="logo">
            <i class="el-icon-s-shop"></i>
          </div>
          <h1 class="welcome-title">校园二手交易平台</h1>
          <p class="welcome-subtitle">让闲置物品找到新主人，开启绿色校园生活</p>
          <div class="feature-list">
            <div class="feature-item">
              <div class="feature-icon">
                <i class="el-icon-check"></i>
              </div>
              <span>安全可靠的交易环境</span>
            </div>
            <div class="feature-item">
              <div class="feature-icon">
                <i class="el-icon-check"></i>
              </div>
              <span>便捷的校园交易体验</span>
            </div>
            <div class="feature-item">
              <div class="feature-icon">
                <i class="el-icon-check"></i>
              </div>
              <span>丰富的商品种类</span>
            </div>
          </div>
          <div class="decoration">
            <div class="circle circle-1"></div>
            <div class="circle circle-2"></div>
            <div class="circle circle-3"></div>
          </div>
        </div>
      </div>

      <!-- 右侧登录表单 -->
      <div class="form-section">
        <div class="form-content">
          <div class="form-header">
            <h2 class="form-title">欢迎回来</h2>
            <p class="form-subtitle">请登录您的账户，开启交易之旅</p>
          </div>

          <el-form ref="form" :model="userForm" class="login-form">
            <div class="input-group">
              <div class="input-icon">
                <i class="el-icon-user"></i>
              </div>
              <el-input
                  placeholder="请输入手机号"
                  v-model="userForm.accountNumber"
                  class="login-input"
                  size="large">
              </el-input>
            </div>

            <div class="input-group">
              <div class="input-icon">
                <i class="el-icon-lock"></i>
              </div>
              <el-input
                  placeholder="请输入密码"
                  v-model="userForm.userPassword"
                  class="login-input"
                  @keyup.enter.native="login"
                  show-password
                  size="large">
              </el-input>
            </div>

            <el-button
                type="primary"
                class="login-btn"
                @click="login"
                :loading="loading">
              <span v-if="!loading">
                <i class="el-icon-s-promotion"></i>

                <span style="color: #000">立即登录</span>
              </span>
              <span v-else>登录中...</span>
            </el-button>
          </el-form>

          <div class="form-footer">

            <div class="footer-links">
              <router-link to="/sign-in" class="link-item register-link">
                <i class="el-icon-user"></i>
                <span style="color: #000">注册新账户</span>
              </router-link>
              <router-link to="/login-admin" class="link-item admin-link">
                <i class="el-icon-s-custom"></i>
                <span>管理员登录</span>
              </router-link>
            </div>
            <p class="agreement">
              登录即表示您同意<span>《用户协议》</span>和<span>《隐私政策》</span>
            </p>
          </div>
        </div>
      </div>
    </div>

    <!-- 背景装饰 -->
    <div class="bg-decorations">
      <div class="bg-dot dot-1"></div>
      <div class="bg-dot dot-2"></div>
      <div class="bg-dot dot-3"></div>
    </div>
  </div>
</template>

<script>
export default {
  name: "login",
  data() {
    return {
      userForm: {
        accountNumber: '',
        userPassword: ''
      },
      loading: false
    };
  },

  methods: {
    login() {
      if (!this.userForm.accountNumber || !this.userForm.userPassword) {
        this.$message.warning('请输入手机号和密码');
        return;
      }

      // 手机号格式验证
      const phoneRegex = /^1[3-9]\d{9}$/;
      if (!phoneRegex.test(this.userForm.accountNumber)) {
        this.$message.warning('请输入正确的手机号');
        return;
      }

      // 密码长度验证
      if (this.userForm.userPassword.length < 6) {
        this.$message.warning('密码长度不能少于6位');
        return;
      }

      this.loading = true;
      this.$api.userLogin({
        accountNumber: this.userForm.accountNumber,
        userPassword: this.userForm.userPassword
      }).then(res => {
        console.log(res);
        if (res.status_code === 1) {
          res.data.signInTime = res.data.signInTime.substring(0,10);
          this.$globalData.userInfo = res.data;
          this.$message.success('登录成功！');
          setTimeout(() => {
            this.$router.replace({path: '/index'});
          }, 500);
        } else {
          this.$message.error(res.msg);
        }
      }).catch(error => {
        this.$message.error('登录失败，请稍后重试');
        console.error(error);
      }).finally(() => {
        this.loading = false;
      });
    }
  }
}
</script>

<style scoped>
.login-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background-image: url("../../img/bg_student.jpg");
  padding: 20px;
  position: relative;
  overflow: hidden;
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}

.login-card {
  width: 950px;
  height: 580px;
  background: white;
  border-radius: 24px;
  box-shadow:
      0 20px 60px rgba(93, 103, 208, 0.1),
      0 8px 32px rgba(93, 103, 208, 0.08),
      inset 0 1px 0 rgba(255, 255, 255, 0.8);
  display: flex;
  overflow: hidden;
  position: relative;
  z-index: 10;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.login-card:hover {
  transform: translateY(-2px);
  box-shadow:
      0 25px 70px rgba(93, 103, 208, 0.15),
      0 12px 40px rgba(93, 103, 208, 0.1),
      inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

/* 左侧欢迎区域 */
.welcome-section {
  flex: 1.1;
  background: linear-gradient(135deg, #FFE60F 0%, #FDF39A 50%, #83daa3 100%);
  color: #000;
  padding: 60px 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.welcome-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background:
      radial-gradient(circle at 20% 80%, rgba(255, 255, 255, 0.15) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(255, 255, 255, 0.1) 0%, transparent 50%);
}

.welcome-content {
  text-align: center;
  position: relative;
  z-index: 1;
  width: 100%;
}

.logo {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.2) 0%, rgba(255, 255, 255, 0.1) 100%);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 40px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.25);
  box-shadow:
      0 8px 32px rgba(0, 0, 0, 0.1),
      inset 0 1px 0 rgba(255, 255, 255, 0.3);
  transition: transform 0.3s ease;
}

.logo:hover {
  transform: scale(1.05);
}

.logo i {
  font-size: 36px;
  color: #000;
}

.welcome-title {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 16px;
  color: #000;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.welcome-subtitle {
  font-size: 16px;
  opacity: 0.9;
  margin-bottom: 50px;
  color: #e74c3c;
  line-height: 1.6;
}

.feature-list {
  text-align: left;
  max-width: 280px;
  margin: 0 auto;
}

.feature-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  font-size: 15px;
  padding: 14px 20px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.3s ease;
  cursor: default;
}

.feature-item:hover {
  background: rgba(255, 255, 255, 0.25);
  transform: translateX(5px);
}

.feature-icon {
  width: 24px;
  height: 24px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 12px;
  flex-shrink: 0;
}

.feature-icon i {
  font-size: 12px;
  color: #000;
}

.feature-item span {
  color: #000;
  font-weight: 500;
}

.decoration {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  pointer-events: none;
}

.circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
}

.circle-1 {
  width: 100px;
  height: 100px;
  top: 10%;
  left: 10%;
}

.circle-2 {
  width: 60px;
  height: 60px;
  bottom: 20%;
  right: 15%;
}

.circle-3 {
  width: 40px;
  height: 40px;
  bottom: 40%;
  left: 15%;
}

/* 右侧表单区域 */
.form-section {
  flex: 0.9;
  padding: 70px 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
}

.form-content {
  width: 100%;
  max-width: 340px;
}

.form-header {
  margin-bottom: 40px;
  text-align: center;
}

.form-title {
  font-size: 28px;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 12px;
  background: #000000;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.form-subtitle {
  color: #666;
  font-size: 15px;
  line-height: 1.5;
}

.login-form {
  width: 100%;
}

.input-group {
  position: relative;
  margin-bottom: 32px;
}

.input-icon {
  position: absolute;
  left: 20px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 2;
  color: #FFE60F;
  font-size: 18px;
  transition: all 0.3s ease;
}

.input-label {
  position: absolute;
  left: 20px;
  top: 18px;
  font-size: 14px;
  color: #999;
  transition: all 0.3s ease;
  pointer-events: none;
  z-index: 1;
  padding: 0 4px;
  background: white;
}

.login-input >>> .el-input__inner {
  padding-left: 56px;
  height: 56px;
  border-radius: 16px;
  border: 2px solid #eef1ff;
  background: #fafbff;
  font-size: 15px;
  transition: all 0.3s ease;
  font-family: inherit;
}

.login-input >>> .el-input__inner:focus {
  border-color: #FFE60F;
  background: white;
  box-shadow: 0 8px 24px rgba(93, 103, 208, 0.15);
  padding-top: 12px;
}

.login-input >>> .el-input__inner:focus + .input-label,
.login-input >>> .el-input__inner:not(:placeholder-shown) + .input-label {
  top: 6px;
  font-size: 12px;
  color: #FFE60F;
  font-weight: 500;
}

.login-input >>> .el-input__inner:hover {
  border-color: #c2c8ff;
  background: #f5f7ff;
}

.login-input >>> .el-input__inner::placeholder {
  color: #b0b5d8;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.login-input >>> .el-input__inner:focus::placeholder {
  opacity: 1;
}

.login-btn {
  width: 100%;
  height: 56px;
  border-radius: 16px;
  background: linear-gradient(135deg, #FFE60F 0%, #FDF39A 100%);
  border: none;
  font-size: 16px;
  font-weight: 600;
  margin-top: 8px;
  transition: all 0.3s ease;
  box-shadow: 0 8px 24px rgba(93, 103, 208, 0.3);
  letter-spacing: 1px;
}

.login-btn:hover {
  background: linear-gradient(135deg, #FDF39A 0%, #83daa3 100%);
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(93, 103, 208, 0.4);
}

.login-btn:active {
  transform: translateY(0);
  box-shadow: 0 4px 16px rgba(93, 103, 208, 0.3);
}

.login-btn i {
  margin-right: 8px;
}

.form-footer {
  margin-top: 40px;
}

.divider {
  display: flex;
  align-items: center;
  margin: 24px 0;
  color: #ccc;
  font-size: 14px;
}

.divider::before,
.divider::after {
  content: '';
  flex: 1;
  height: 1px;
  background: linear-gradient(to right, transparent, #eef1ff, transparent);
}

.divider span {
  padding: 0 16px;
  color: #999;
}

.footer-links {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 24px;
}

.link-item {
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
  padding: 12px 20px;
  border-radius: 12px;
  flex: 1;
  min-width: 120px;
}

.register-link {
  color: #FFE60F;
  background: #f5f7ff;
  border: 2px solid #eef1ff;
}

.admin-link {
  color: #ff6b6b;
  background: #fff5f5;
  border: 2px solid #ffeaea;
}

.link-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}

.register-link:hover {
  background: #FFE60F;
  color: #000;
  border-color: #FFE60F;
}

.admin-link:hover {
  background: #ff6b6b;
  color: #000;
  border-color: #ff6b6b;
}

.link-item i {
  margin-right: 8px;
  font-size: 14px;
}

.agreement {
  text-align: center;
  color: #999;
  font-size: 12px;
  line-height: 1.6;
  margin-top: 20px;
}

.agreement span {
  color: #FFE60F;
  cursor: pointer;
  transition: color 0.3s ease;
}

.agreement span:hover {
  color: #FDF39A;
  text-decoration: underline;
}

/* 背景装饰 */
.bg-decorations {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  pointer-events: none;
}

.bg-dot {
  position: absolute;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(93, 103, 208, 0.1) 0%, rgba(124, 131, 230, 0.05) 100%);
}

.dot-1 {
  width: 200px;
  height: 200px;
  top: 10%;
  right: 5%;
}

.dot-2 {
  width: 150px;
  height: 150px;
  bottom: 15%;
  left: 5%;
}

.dot-3 {
  width: 100px;
  height: 100px;
  top: 50%;
  left: 10%;
}

/* 响应式设计 */
@media (max-width: 992px) {
  .login-card {
    width: 90%;
    max-width: 800px;
    height: auto;
    min-height: 500px;
  }

  .welcome-section,
  .form-section {
    padding: 40px 30px;
  }
}

@media (max-width: 768px) {
  .login-card {
    flex-direction: column;
    height: auto;
    width: 95%;
    max-width: 450px;
  }

  .welcome-section {
    padding: 40px 30px;
    border-radius: 24px 24px 0 0;
  }

  .form-section {
    padding: 40px 30px;
    border-radius: 0 0 24px 24px;
  }

  .welcome-title {
    font-size: 24px;
  }

  .form-title {
    font-size: 24px;
  }

  .feature-list {
    max-width: 100%;
  }

  .footer-links {
    flex-direction: column;
  }

  .link-item {
    width: 100%;
  }
}

@media (max-width: 480px) {
  .login-container {
    padding: 16px;
  }

  .welcome-section,
  .form-section {
    padding: 32px 24px;
  }

  .welcome-title {
    font-size: 22px;
  }

  .form-title {
    font-size: 22px;
  }

  .feature-item {
    padding: 12px 16px;
    font-size: 14px;
  }

  .login-input >>> .el-input__inner {
    height: 52px;
    font-size: 14px;
  }

  .login-btn {
    height: 52px;
    font-size: 15px;
  }
}

/* 加载动画 */
.login-btn >>> .el-icon-loading {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

/* 表单输入错误状态 */
.login-input >>> .el-input__inner.is-error {
  border-color: #ff6b6b;
  animation: shake 0.5s ease;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-5px); }
  40%, 80% { transform: translateX(5px); }
}
</style>
