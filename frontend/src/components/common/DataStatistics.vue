<template>
  <div class="statistics-container">
    <!-- 页面标题 -->
    <div class="page-header">
      <h2 class="page-title">数据统计分析</h2>
      <div class="header-actions">
        <el-button
            type="primary"
            icon="el-icon-refresh"
            size="small"
            @click="fetchAllStatisticsData"
            class="refresh-btn"
            :loading="isLoading">
          刷新数据
        </el-button>
      </div>
    </div>

    <!-- 平台交易数据概览 -->
    <el-card class="data-card overview-card" shadow="hover" v-loading="isLoading">
      <div slot="header" class="card-header">
        <span class="card-title"><i class="el-icon-data-line"></i> 平台交易数据概览</span>
      </div>
      <el-row :gutter="20" class="data-row">
        <el-col :xs="24" :sm="12" :md="6" v-for="(item, index) in tradingDataList" :key="index">
          <div class="stat-card" :class="item.class">
            <div class="stat-icon">
              <i :class="item.icon"></i>
            </div>
            <div class="stat-content">
              <div class="stat-title">{{ item.title }}</div>
              <div class="stat-value">{{ item.prefix }}{{ item.value }}</div>
            </div>
          </div>
        </el-col>
      </el-row>
    </el-card>


    <!-- 图表区域 -->
    <el-row :gutter="20" class="chart-container">
      <!-- 月度交易统计 -->
      <el-col :xs="24" :md="12">
        <el-card class="data-card chart-card" shadow="hover" v-loading="isLoading">
          <div slot="header" class="card-header">
            <span class="card-title"><i class="el-icon-data-analysis"></i> 月度交易统计</span>
          </div>
          <div ref="monthlyChart" class="chart"></div>
        </el-card>
      </el-col>

      <!-- 商品分类统计 -->
      <el-col :xs="24" :md="12">
        <el-card class="data-card chart-card" shadow="hover" v-loading="isLoading">
          <div slot="header" class="card-header">
            <span class="card-title"><i class="el-icon-pie-chart"></i> 商品分类统计</span>
          </div>
          <div ref="categoryChart" class="chart"></div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 页面底部空间，防止内容被截断 -->
    <div class="page-bottom-space"></div>
  </div>
</template>

<script>
import * as echarts from 'echarts';

export default {
  name: "DataStatistics",
  data() {
    return {
      isLoading: false,
      tradingData: {
        totalOrders: 0,
        totalAmount: 0,
        currentMonthOrders: 0,
        currentMonthAmount: 0
      },
      userData: {
        totalUsers: 0,
        newUsers: 0,
        activeUsers: 0
      },
      monthlyData: [],
      categoryData: [],
      monthlyChart: null,
      categoryChart: null
    }
  },
  computed: {
    tradingDataList() {
      return [
        {
          title: '总交易订单',
          value: this.tradingData.totalOrders,
          icon: 'el-icon-tickets',
          prefix: '',
          class: 'blue-card'
        },
        {
          title: '总交易金额',
          value: this.tradingData.totalAmount,
          icon: 'el-icon-money',
          prefix: '¥',
          class: 'green-card'
        },
        {
          title: '当月交易订单',
          value: this.tradingData.currentMonthOrders,
          icon: 'el-icon-document',
          prefix: '',
          class: 'orange-card'
        },
        {
          title: '当月交易金额',
          value: this.tradingData.currentMonthAmount,
          icon: 'el-icon-wallet',
          prefix: '¥',
          class: 'purple-card'
        }
      ];
    },
    userDataList() {
      return [
        {
          title: '总用户数',
          value: this.userData.totalUsers,
          icon: 'el-icon-user-solid',
          class: 'blue-card'
        },
        {
          title: '本月新增用户',
          value: this.userData.newUsers,
          icon: 'el-icon-coordinate',
          class: 'green-card'
        },
        {
          title: '活跃用户数',
          value: this.userData.activeUsers,
          icon: 'el-icon-star-on',
          class: 'orange-card'
        }
      ];
    }
  },
  mounted() {
    this.fetchAllStatisticsData();
    // 添加窗口大小变化监听，以便调整图表大小
    window.addEventListener('resize', this.resizeCharts);
  },
  beforeDestroy() {
    // 组件销毁前移除监听器
    window.removeEventListener('resize', this.resizeCharts);
  },
  methods: {
    fetchAllStatisticsData() {
      this.isLoading = true;

      // 使用Promise.all同时请求多个接口
      Promise.all([
        // 获取平台交易数据
        this.$api.getTradingData({}),
        // 获取用户统计数据
        this.$api.getUserStatistics({}),
        // 获取月度交易统计
        this.$api.getMonthlyStatistics({}),
        // 获取商品分类统计
        this.$api.getCategoryStatistics({})
      ]).then(([tradingRes, userRes, monthlyRes, categoryRes]) => {
        // 处理平台交易数据
        if (tradingRes.status_code === 1) {
          this.tradingData = tradingRes.data;
        }

        // 处理用户统计数据
        if (userRes.status_code === 1) {
          this.userData = userRes.data;
        }

        // 处理月度交易统计
        if (monthlyRes.status_code === 1) {
          this.monthlyData = monthlyRes.data;
        }

        // 处理商品分类统计
        if (categoryRes.status_code === 1) {
          this.categoryData = categoryRes.data;
        }

        // 延迟初始化图表，确保DOM已经渲染
        this.$nextTick(() => {
          this.initMonthlyChart();
          this.initCategoryChart();
        });
      }).catch(error => {
        console.error('获取统计数据失败', error);
        this.$message.error('获取统计数据失败，请稍后重试');
      }).finally(() => {
        this.isLoading = false;
      });
    },
    resizeCharts() {
      if (this.monthlyChart) {
        this.monthlyChart.resize();
      }
      if (this.categoryChart) {
        this.categoryChart.resize();
      }
    },
    initMonthlyChart() {
      if (this.monthlyChart) {
        this.monthlyChart.dispose();
      }

      if (!this.$refs.monthlyChart) {
        return;
      }

      this.monthlyChart = echarts.init(this.$refs.monthlyChart);

      const months = this.monthlyData.map(item => item.month);
      const orderCounts = this.monthlyData.map(item => item.orderCount);
      const orderAmounts = this.monthlyData.map(item => item.orderAmount);

      const option = {
        backgroundColor: 'transparent',
        tooltip: {
          trigger: 'axis',
          axisPointer: {
            type: 'shadow'
          },
          backgroundColor: 'rgba(255, 255, 255, 0.95)',
          borderColor: '#e4e7ed',
          borderWidth: 1,
          textStyle: {
            color: '#333'
          },
          formatter: function(params) {
            let tooltip = `<div style="font-weight: 600; margin-bottom: 5px;">${params[0].name}</div>`;
            params.forEach(param => {
              let value = param.seriesName === '交易金额' ? '¥' + param.value.toLocaleString() : param.value.toLocaleString();
              tooltip += `<div>${param.marker} <span style="color: #666;">${param.seriesName}:</span> <span style="font-weight: 600; color: ${param.color}">${value}</span></div>`;
            });
            return tooltip;
          }
        },
        legend: {
          data: ['订单数量', '交易金额'],
          top: 10,
          textStyle: {
            fontSize: 12,
            color: '#666'
          },
          itemGap: 20
        },
        grid: {
          left: '5%',
          right: '5%',
          bottom: '15%',
          top: '15%',
          containLabel: true
        },
        xAxis: {
          type: 'category',
          data: months,
          axisLabel: {
            interval: 0,
            rotate: 45,
            fontSize: 12,
            color: '#666',
            margin: 8
          },
          axisLine: {
            lineStyle: {
              color: '#dcdfe6'
            }
          },
          axisTick: {
            alignWithLabel: true,
            lineStyle: {
              color: '#dcdfe6'
            }
          },
          splitLine: {
            show: false
          }
        },
        yAxis: [
          {
            type: 'value',
            name: '订单数量',
            position: 'left',
            nameTextStyle: {
              fontSize: 12,
              color: '#666',
              padding: [0, 0, 0, 50]
            },
            axisLine: {
              show: true,
              lineStyle: {
                color: '#409EFF'
              }
            },
            axisLabel: {
              color: '#666'
            },
            splitLine: {
              lineStyle: {
                type: 'dashed',
                color: '#ebeef5'
              }
            }
          },
          {
            type: 'value',
            name: '交易金额',
            position: 'right',
            nameTextStyle: {
              fontSize: 12,
              color: '#666',
              padding: [0, 50, 0, 0]
            },
            axisLine: {
              show: true,
              lineStyle: {
                color: '#67C23A'
              }
            },
            axisLabel: {
              color: '#666',
              formatter: '¥{value}'
            },
            splitLine: {
              show: false
            }
          }
        ],
        series: [
          {
            name: '订单数量',
            type: 'bar',
            yAxisIndex: 0,
            data: orderCounts,
            barWidth: '50%',
            itemStyle: {
              color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: '#83bff6' },
                { offset: 0.5, color: '#188df0' },
                { offset: 1, color: '#188df0' }
              ]),
              borderRadius: [6, 6, 0, 0],
              shadowColor: 'rgba(64, 158, 255, 0.3)',
              shadowBlur: 8
            },
            emphasis: {
              itemStyle: {
                color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                  { offset: 0, color: '#8cc5ff' },
                  { offset: 0.7, color: '#1d8ce0' },
                  { offset: 1, color: '#1d8ce0' }
                ])
              }
            }
          },
          {
            name: '交易金额',
            type: 'line',
            yAxisIndex: 1,
            data: orderAmounts,
            smooth: true,
            lineStyle: {
              color: '#67C23A',
              width: 4,
              shadowColor: 'rgba(103, 194, 58, 0.3)',
              shadowBlur: 10
            },
            symbol: 'circle',
            symbolSize: 10,
            itemStyle: {
              color: '#67C23A',
              borderWidth: 3,
              borderColor: '#fff',
              shadowColor: 'rgba(0, 0, 0, 0.1)',
              shadowBlur: 5
            },
            areaStyle: {
              color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
                { offset: 0, color: 'rgba(103, 194, 58, 0.3)' },
                { offset: 1, color: 'rgba(103, 194, 58, 0.05)' }
              ])
            }
          }
        ]
      };

      this.monthlyChart.setOption(option);
    },
    initCategoryChart() {
      if (this.categoryChart) {
        this.categoryChart.dispose();
      }

      if (!this.$refs.categoryChart) {
        return;
      }

      this.categoryChart = echarts.init(this.$refs.categoryChart);

      // 设置饼图的颜色 - 使用更柔和的渐变色
      const colors = [
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#4E9DFF' },
          { offset: 1, color: '#6AB0FF' }
        ]),
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#36CBCB' },
          { offset: 1, color: '#4CD4D4' }
        ]),
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#FAD961' },
          { offset: 1, color: '#F76B1C' }
        ]),
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#9B8BFA' },
          { offset: 1, color: '#A799FF' }
        ]),
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#FF708B' },
          { offset: 1, color: '#FF8AA3' }
        ]),
        new echarts.graphic.LinearGradient(0, 0, 0, 1, [
          { offset: 0, color: '#33C68F' },
          { offset: 1, color: '#4CD9A1' }
        ])
      ];

      const option = {
        backgroundColor: 'transparent',
        tooltip: {
          trigger: 'item',
          backgroundColor: 'rgba(255, 255, 255, 0.95)',
          borderColor: '#e4e7ed',
          borderWidth: 1,
          textStyle: {
            color: '#333'
          },
          formatter: '{a} <br/>{b}: <span style="font-weight: 600;">{c}</span> ({d}%)'
        },
        legend: {
          orient: 'vertical',
          left: 10,
          top: 'center',
          textStyle: {
            fontSize: 12,
            color: '#666'
          },
          formatter: function(name) {
            return name.length > 8 ? name.slice(0, 8) + '...' : name;
          },
          data: this.categoryData.map(item => item.categoryName)
        },
        color: colors,
        series: [
          {
            name: '商品分类',
            type: 'pie',
            radius: ['50%', '75%'],
            center: ['60%', '50%'],
            avoidLabelOverlap: true,
            itemStyle: {
              borderColor: '#fff',
              borderWidth: 3,
              shadowColor: 'rgba(0, 0, 0, 0.1)',
              shadowBlur: 8
            },
            label: {
              show: true,
              position: 'outside',
              formatter: '{b}\n{c} ({d}%)',
              fontSize: 12,
              lineHeight: 18,
              color: '#666'
            },
            emphasis: {
              scale: true,
              scaleSize: 10,
              label: {
                show: true,
                fontSize: 14,
                fontWeight: 'bold',
                color: '#333'
              },
              itemStyle: {
                shadowBlur: 15,
                shadowOffsetX: 0,
                shadowColor: 'rgba(0, 0, 0, 0.15)'
              }
            },
            labelLine: {
              show: true,
              length: 20,
              length2: 15,
              smooth: true,
              lineStyle: {
                width: 1.5,
                type: 'dashed',
                color: '#dcdfe6'
              }
            },
            data: this.categoryData.map((item, index) => ({
              value: item.count,
              name: item.categoryName,
              itemStyle: {
                color: colors[index % colors.length]
              }
            })),
            animationType: 'scale',
            animationEasing: 'elasticOut',
            animationDelay: function(idx) {
              return Math.random() * 200;
            }
          }
        ]
      };

      this.categoryChart.setOption(option);
    }
  }
}
</script>

<style scoped>
.statistics-container {
  padding: 25px;
  min-height: calc(100vh - 190px);
  background: linear-gradient(135deg, #f5f7fa 0%, #f0f4f8 100%);
  position: relative;
}

/* 页面标题样式 */
.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 25px;
  background: #ffffff;
  padding: 20px 25px;
  border-radius: 16px;
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.2);
  color: white;
}

.page-title {
  font-size: 24px;
  font-weight: 600;
  margin: 0;
  letter-spacing: 0.5px;
}

.refresh-btn {
  border-radius: 25px;
  padding: 10px 24px;
  background: rgba(255, 255, 255, 0.2);
  border: 1px solid rgb(183, 58, 58);
  color: #000000;
  font-weight: 500;
  transition: all 0.3s ease;
}

.refresh-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

/* 数据卡片样式 */
.data-card {
  border-radius: 16px;
  margin-bottom: 25px;
  border: none;
  transition: all 0.4s ease;
  overflow: hidden;
  background: white;
}

.data-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1) !important;
}

.card-header {
  padding: 20px 25px;
  border-bottom: 1px solid #f0f2f5;
  background: linear-gradient(to right, #f8fafc, #ffffff);
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  color: #2c3e50;
  display: flex;
  align-items: center;
}

.card-title i {
  margin-right: 10px;
  font-size: 22px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 统计卡片样式 */
.data-row {
  padding: 15px 10px;
}

.stat-card {
  background: white;
  border-radius: 16px;
  padding: 25px;
  display: flex;
  align-items: center;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.4s ease;
  margin-bottom: 20px;
  position: relative;
  overflow: hidden;
  height: 100%;
  min-height: 140px;
  border: 1px solid rgba(240, 242, 245, 0.8);
}

.stat-card:hover {
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.15);
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 6px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.8), transparent);
  transform: translateX(-100%);
  transition: transform 0.6s ease;
}

.stat-card:hover::before {
  transform: translateX(100%);
}

.blue-card {
  border-top: 4px solid #409EFF;
}

.green-card {
  border-top: 4px solid #67C23A;
}

.orange-card {
  border-top: 4px solid #E6A23C;
}

.purple-card {
  border-top: 4px solid #9B8BFA;
}

.stat-icon {
  width: 70px;
  height: 70px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 25px;
  flex-shrink: 0;
  background: linear-gradient(135deg, #f0f7ff 0%, #e6f0ff 100%);
  box-shadow: inset 0 0 20px rgba(64, 158, 255, 0.1);
}

.blue-card .stat-icon {
  background: linear-gradient(135deg, #e6f0ff 0%, #d4e5ff 100%);
  color: #409EFF;
}

.green-card .stat-icon {
  background: linear-gradient(135deg, #f0f9eb 0%, #e1f3d8 100%);
  color: #67C23A;
}

.orange-card .stat-icon {
  background: linear-gradient(135deg, #fdf6ec 0%, #faecd8 100%);
  color: #E6A23C;
}

.purple-card .stat-icon {
  background: linear-gradient(135deg, #f3f0ff 0%, #e9e6ff 100%);
  color: #9B8BFA;
}

.stat-icon i {
  font-size: 32px;
}

.stat-content {
  flex: 1;
}

.stat-title {
  font-size: 16px;
  color: #5e6d82;
  margin-bottom: 15px;
  font-weight: 500;
  letter-spacing: 0.3px;
}

.stat-value {
  font-size: 32px;
  font-weight: 700;
  letter-spacing: 1px;
  background: linear-gradient(135deg, #2c3e50 0%, #4a6491 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.blue-card .stat-value {
  background: linear-gradient(135deg, #409EFF 0%, #1d8ce0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.green-card .stat-value {
  background: linear-gradient(135deg, #67C23A 0%, #5daf34 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.orange-card .stat-value {
  background: linear-gradient(135deg, #E6A23C 0%, #cf9236 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.purple-card .stat-value {
  background: linear-gradient(135deg, #9B8BFA 0%, #7b6cf0 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 图表样式 */
.chart-container {
  margin-top: 25px;
  margin-bottom: 50px;
}

.chart-card {
  height: 560px;
  overflow: hidden;
  border-radius: 20px;
}

.chart {
  height: 440px;
  width: 100%;
  padding: 15px;
}

/* 添加页面底部空间 */
.page-bottom-space {
  height: 80px;
  width: 100%;
}

/* 响应式调整 */
@media screen and (max-width: 768px) {
  .statistics-container {
    padding: 15px;
  }

  .page-header {
    flex-direction: column;
    align-items: flex-start;
    padding: 15px;
    margin-bottom: 20px;
  }

  .header-actions {
    margin-top: 15px;
    width: 100%;
  }

  .refresh-btn {
    width: 100%;
    padding: 12px 20px;
  }

  .stat-card {
    min-height: 120px;
    padding: 20px;
    margin-bottom: 15px;
  }

  .stat-icon {
    width: 60px;
    height: 60px;
    margin-right: 20px;
    border-radius: 16px;
  }

  .stat-icon i {
    font-size: 26px;
  }

  .stat-value {
    font-size: 26px;
  }

  .stat-title {
    font-size: 14px;
    margin-bottom: 10px;
  }

  .chart-card {
    height: 450px;
    margin-bottom: 25px;
  }

  .chart {
    height: 380px;
    padding: 10px;
  }
}

@media screen and (max-width: 480px) {
  .page-title {
    font-size: 20px;
  }

  .card-title {
    font-size: 16px;
  }

  .card-title i {
    font-size: 18px;
  }

  .stat-card {
    padding: 15px;
    min-height: 100px;
  }

  .stat-icon {
    width: 50px;
    height: 50px;
    margin-right: 15px;
    border-radius: 12px;
  }

  .stat-icon i {
    font-size: 22px;
  }

  .stat-value {
    font-size: 22px;
  }

  .stat-title {
    font-size: 13px;
  }

  .chart-card {
    height: 400px;
  }

  .chart {
    height: 340px;
  }
}

/* 添加加载动画效果 */
@keyframes cardEnter {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.stat-card {
  animation: cardEnter 0.5s ease-out forwards;
}

.stat-card:nth-child(1) { animation-delay: 0.1s; }
.stat-card:nth-child(2) { animation-delay: 0.2s; }
.stat-card:nth-child(3) { animation-delay: 0.3s; }
.stat-card:nth-child(4) { animation-delay: 0.4s; }
</style>
