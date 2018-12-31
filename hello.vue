<template>
  <div id="app" class="hello-world-container">
    <!-- 主要显示区域 -->
    <div class="content-wrapper">
      <h1 class="main-title" @click="toggleAnimation">
        {{ displayText }}
      </h1>
      
      <!-- 动态效果控制按钮 -->
      <div class="controls">
        <button
          v-for="style in textStyles"
          :key="style.name"
          @click="changeStyle(style)"
          :class="['style-btn', { active: currentStyle === style.name }]"
          :disabled="currentStyle === style.name"
        >
          {{ style.name }}
        </button>
      </div>
      
      <!-- 状态显示 -->
      <div class="status-info">
        <p>点击标题切换动画效果</p>
        <p>当前样式: {{ currentStyle }}</p>
        <p>点击次数: {{ clickCount }}</p>
      </div>
      
      <!-- 装饰性元素 -->
      <div class="decorative-elements">
        <div
          v-for="n in 5"
          :key="n"
          class="floating-element"
          :style="{ animationDelay: `${n * 0.2}s` }"
        ></div>
      </div>
    </div>
    
    <!-- 页脚信息 -->
    <footer class="app-footer">
      <p>Vue.js Hello World Component</p>
      <p>Build with ❤️ using Vue 3</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'HelloWorld',
  
  // 组件数据
  data() {
    return {
      displayText: 'Hello World',
      clickCount: 0,
      currentStyle: 'default',
      isAnimating: false,
      
      // 可用的文本样式配置
      textStyles: [
        { name: 'default', class: 'default-style' },
        { name: 'glow', class: 'glow-style' },
        { name: 'rainbow', class: 'rainbow-style' },
        { name: 'pulse', class: 'pulse-style' }
      ]
    }
  },
  
  // 计算属性
  computed: {
    // 根据当前样式返回对应的 CSS 类
    currentTextStyle() {
      const style = this.textStyles.find(s => s.name === this.currentStyle)
      return style ? style.class : 'default-style'
    }
  },
  
  // 方法
  methods: {
    // 切换动画效果
    toggleAnimation() {
      this.clickCount++
      this.isAnimating = !this.isAnimating
      
      // 添加点击反馈
      this.$nextTick(() => {
        const title = document.querySelector('.main-title')
        if (title) {
          title.classList.add('click-animation')
          setTimeout(() => {
            title.classList.remove('click-animation')
          }, 300)
        }
      })
    },
    
    // 改变文本样式
    changeStyle(style) {
      if (this.currentStyle !== style.name) {
        this.currentStyle = style.name
        this.clickCount++
        
        // 添加样式切换动画
        const title = document.querySelector('.main-title')
        if (title) {
          title.classList.add('style-change-animation')
          setTimeout(() => {
            title.classList.remove('style-change-animation')
          }, 500)
        }
      }
    },
    
    // 重置状态
    resetState() {
      this.clickCount = 0
      this.currentStyle = 'default'
      this.isAnimating = false
    }
  },
  
  // 生命周期钩子
  mounted() {
    console.log('HelloWorld component mounted successfully!')
    console.log('Display text:', this.displayText)
    
    // 添加键盘快捷键支持
    document.addEventListener('keydown', (event) => {
      if (event.key === 'r' || event.key === 'R') {
        this.resetState()
      }
    })
  },
  
  // 组件卸载时清理事件监听器
  beforeUnmount() {
    document.removeEventListener('keydown', this.resetState)
  }
}
</script>

<style>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* 主容器样式 */
.hello-world-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Arial', sans-serif;
  color: white;
  overflow: hidden;
  position: relative;
}

/* 内容包装器 */
.content-wrapper {
  text-align: center;
  padding: 2rem;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  position: relative;
  z-index: 10;
}

/* 主标题样式 */
.main-title {
  font-size: 3.5rem;
  font-weight: bold;
  margin-bottom: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  user-select: none;
  position: relative;
  padding: 1rem 2rem;
  border-radius: 12px;
  background: rgba(0, 0, 0, 0.2);
  border: 2px solid transparent;
}

/* 默认样式 */
.default-style {
  color: #ffffff;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

/* 发光样式 */
.glow-style {
  color: #00ff88;
  text-shadow:
    0 0 10px #00ff88,
    0 0 20px #00ff88,
    0 0 30px #00ff88,
    0 0 40px #00ff88;
}

/* 彩虹样式 */
.rainbow-style {
  background: linear-gradient(90deg, #ff0000, #ff7f00, #ffff00, #00ff00, #0000ff, #4b0082, #9400d3);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: rainbow 3s linear infinite;
}

/* 脉冲样式 */
.pulse-style {
  color: #ff6b6b;
  animation: pulse 2s infinite;
}

/* 标题悬停效果 */
.main-title:hover {
  transform: translateY(-5px);
  border-color: rgba(255, 255, 255, 0.5);
}

/* 点击动画 */
.click-animation {
  transform: scale(1.05);
  background: rgba(255, 255, 255, 0.1);
}

/* 样式切换动画 */
.style-change-animation {
  animation: styleChange 0.5s ease-in-out;
}

/* 控制按钮区域 */
.controls {
  margin: 1.5rem 0;
  display: flex;
  gap: 0.8rem;
  flex-wrap: wrap;
  justify-content: center;
}

/* 样式按钮 */
.style-btn {
  padding: 0.6rem 1.2rem;
  border: none;
  border-radius: 25px;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9rem;
  backdrop-filter: blur(5px);
}

/* 按钮悬停效果 */
.style-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

/* 激活按钮样式 */
.style-btn.active {
  background: rgba(255, 255, 255, 0.4);
  font-weight: bold;
}

/* 按钮禁用状态 */
.style-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

/* 状态信息 */
.status-info {
  margin: 1.5rem 0;
  padding: 1rem;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 10px;
  font-size: 0.9rem;
  line-height: 1.6;
}

/* 装饰性浮动元素 */
.decorative-elements {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  overflow: hidden;
}

.floating-element {
  position: absolute;
  width: 20px;
  height: 20px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float 6s infinite ease-in-out;
}

/* 页脚 */
.app-footer {
  position: fixed;
  bottom: 1rem;
  text-align: center;
  font-size: 0.8rem;
  opacity: 0.7;
  animation: fadeInUp 1s ease-out;
}

/* 关键帧动画 */
@keyframes rainbow {
  0% { background-position: 0% 50%; }
  100% { background-position: 100% 50%; }
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); }
  100% { transform: scale(1); }
}

@keyframes styleChange {
  0% { opacity: 0.5; transform: scale(0.9); }
  100% { opacity: 1; transform: scale(1); }
}

@keyframes float {
  0% {
    transform: translateY(100vh) translateX(0) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(-100px) translateX(100px) rotate(360deg);
    opacity: 0;
  }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式设计 */
@media (max-width: 768px) {
  .main-title {
    font-size: 2.5rem;
  }
  
  .content-wrapper {
    padding: 1.5rem;
    margin: 1rem;
  }
  
  .controls {
    gap: 0.5rem;
  }
  
  .style-btn {
    padding: 0.5rem 1rem;
    font-size: 0.8rem;
  }
}

@media (max-width: 480px) {
  .main-title {
    font-size: 2rem;
  }
  
  .hello-world-container {
    padding: 1rem;
  }
}
</style>