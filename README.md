<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <!-- 微信特有meta标签 -->
  <meta name="wechat-mobile-web-app-capable" content="yes">
  <meta name="format-detection" content="telephone=no, email=no">
  <meta name="renderer" content="webkit">
  <title>我的点餐 - 个人专属点菜工具</title>
  <!-- 引入外部资源 -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://cdn.jsdelivr.net/npm/font-awesome@4.7.0/css/font-awesome.min.css" rel="stylesheet">
  <!-- 引入微信JS-SDK（用于分享等功能） -->
  <script src="https://res.wx.qq.com/open/js/jweixin-1.6.0.js"></script>
  
  <!-- Tailwind 配置 -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: '#4361EE', // 主色调：清新蓝（适配微信和iOS）
            secondary: '#3F37C9', // 辅助色：深蓝
            dark: '#2D3748', // 深色文本
            light: '#F8FAFC', // 浅色背景
            muted: '#94A3B8', // 次要文本
          },
          fontFamily: {
            sans: ['-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'Helvetica Neue', 'Arial', 'sans-serif'],
          },
          boxShadow: {
            'card': '0 4px 12px rgba(0, 0, 0, 0.05)', // 适配微信的柔和阴影
            'card-hover': '0 8px 20px rgba(0, 0, 0, 0.08)',
          }
        },
      }
    }
  </script>
  
  <!-- 自定义工具类 -->
  <style type="text/tailwindcss">
    @layer utilities {
      .content-auto {
        content-visibility: auto;
      }
      .scrollbar-hide {
        -ms-overflow-style: none;
        scrollbar-width: none;
      }
      .scrollbar-hide::-webkit-scrollbar {
        display: none;
      }
      .text-shadow {
        text-shadow: 0 1px 2px rgba(0,0,0,0.05);
      }
      .ios-touch {
        -webkit-tap-highlight-color: transparent;
        touch-action: manipulation;
      }
      .wechat-touch {
        -webkit-tap-highlight-color: rgba(67, 97, 238, 0.1);
      }
      .ios-scroll {
        -webkit-overflow-scrolling: touch;
      }
      .wechat-scroll {
        overflow-scrolling: touch;
      }
      .safe-area-bottom {
        padding-bottom: env(safe-area-inset-bottom);
      }
      .safe-area-top {
        padding-top: env(safe-area-inset-top);
      }
      .wechat-padding-top {
        padding-top: constant(safe-area-inset-top);
        padding-top: env(safe-area-inset-top);
      }
      .wechat-padding-bottom {
        padding-bottom: constant(safe-area-inset-bottom);
        padding-bottom: env(safe-area-inset-bottom);
      }
    }
  </style>
  
  <style>
    /* 基础样式优化（适配微信+iOS） */
    body {
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overflow-x: hidden;
      touch-action: pan-y;
    }
    
    /* 修复微信橡皮筋滚动问题 */
    html, body {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }
    
    /* 主内容区滚动容器 */
    .main-scroll-container {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
    }
    
    /* 基础动画定义 */
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    
    @keyframes slideUp {
      from { transform: translateY(20px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.03); }
    }
    
    /* 组件动画类 */
    .animate-fade-in {
      animation: fadeIn 0.3s ease-out forwards;
    }
    
    .animate-slide-up {
      animation: slideUp 0.4s ease-out forwards;
    }
    
    .animate-pulse-slow {
      animation: pulse 2s infinite;
    }
    
    /* 滚动动画延迟 */
    .delay-100 { animation-delay: 0.1s; }
    .delay-200 { animation-delay: 0.2s; }
    .delay-300 { animation-delay: 0.3s; }
    
    /* 加载时的骨架屏动画 */
    .skeleton {
      background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
      background-size: 200% 100%;
      animation: skeleton-loading 1.5s infinite;
    }
    
    @keyframes skeleton-loading {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }
    
    /* 收藏按钮动画 */
    .favorite-btn.active {
      animation: favorite 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }
    
    @keyframes favorite {
      0% { transform: scale(0); }
      50% { transform: scale(1.3); }
      100% { transform: scale(1); }
    }
    
    /* iOS和微信输入框样式优化 */
    input[type="text"],
    input[type="number"] {
      -webkit-appearance: none;
      border-radius: inherit;
      outline: none;
    }
    
    /* 按钮样式优化（微信+iOS风格） */
    .wechat-btn {
      border-radius: 24px;
      transition: all 0.2s ease;
      -webkit-tap-highlight-color: transparent;
    }
    
    .wechat-btn:active {
      transform: scale(0.96);
      opacity: 0.9;
    }
    
    /* 修复微信弹窗滚动穿透问题 */
    .modal-open {
      touch-action: none;
      pointer-events: none;
    }
    
    .modal-open .modal-container {
      pointer-events: auto;
    }
  </style>
</head>

<body class="bg-gray-50 font-sans text-dark antialiased ios-touch wechat-touch">
  <!-- 主滚动容器（修复微信滚动问题） -->
  <div class="main-scroll-container wechat-scroll ios-scroll">
    <!-- 顶部导航栏（适配微信+刘海屏） -->
    <header class="fixed top-0 left-0 right-0 bg-white shadow-sm z-50 transition-all duration-300 wechat-padding-top" id="header">
      <div class="container mx-auto px-4 py-3 flex items-center justify-between">
        <div class="flex items-center space-x-2">
          <i class="fa fa-cutlery text-primary text-2xl"></i>
          <h1 class="text-xl font-bold text-primary">我的点餐</h1>
        </div>
        
        <div class="flex items-center space-x-3">
          <button id="favoriteBtn" class="wechat-btn flex items-center space-x-1 text-sm px-3 py-2 bg-gray-100 hover:bg-gray-200 rounded-full transition-all duration-200 min-w-[90px] justify-center">
            <i class="fa fa-heart-o"></i>
            <span>收藏</span>
          </button>
          
          <button id="historyBtn" class="wechat-btn relative flex items-center justify-center w-10 h-10 rounded-full bg-gray-100 text-dark hover:bg-gray-200 transition-all duration-200">
            <i class="fa fa-history text-base"></i>
          </button>
          
          <button id="cartBtn" class="wechat-btn relative flex items-center justify-center w-10 h-10 rounded-full bg-primary text-white hover:bg-primary/90 transition-all duration-200">
            <i class="fa fa-shopping-cart text-base"></i>
            <span id="cartCount" class="absolute -top-1 -right-1 w-6 h-6 flex items-center justify-center bg-secondary text-white text-xs font-bold rounded-full">0</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 主内容区 -->
    <main class="container mx-auto pt-20 pb-28 px-4">
      <!-- 搜索栏（微信风格优化） -->
      <div class="mb-5 animate-fade-in">
        <div class="relative">
          <input type="text" id="searchInput" placeholder="搜索想吃的菜品..." 
                 class="w-full py-3 px-4 pl-10 rounded-2xl bg-gray-50 shadow-sm focus:bg-white focus:ring-2 focus:ring-primary/30 transition-all duration-200 text-dark">
          <i class="fa fa-search absolute left-4 top-1/2 transform -translate-y-1/2 text-muted"></i>
        </div>
      </div>
      
      <!-- 分类导航（微信滚动优化） -->
      <div class="mb-5 overflow-x-auto scrollbar-hide animate-fade-in delay-100 wechat-scroll ios-scroll">
        <div class="flex space-x-2 pb-2 min-w-max">
          <button class="category-btn wechat-btn active px-4 py-2 rounded-full bg-primary text-white font-medium transition-all duration-200 min-w-[70px] text-center">
            全部
          </button>
          <button class="category-btn wechat-btn px-4 py-2 rounded-full bg-white text-dark font-medium shadow-sm hover:shadow-md transition-all duration-200 min-w-[70px] text-center">
            推荐
          </button>
          <button class="category-btn wechat-btn px-4 py-2 rounded-full bg-white text-dark font-medium shadow-sm hover:shadow-md transition-all duration-200 min-w-[70px] text-center">
            主食
          </button>
          <button class="category-btn wechat-btn px-4 py-2 rounded-full bg-white text-dark font-medium shadow-sm hover:shadow-md transition-all duration-200 min-w-[70px] text-center">
            菜品
          </button>
          <button class="category-btn wechat-btn px-4 py-2 rounded-full bg-white text-dark font-medium shadow-sm hover:shadow-md transition-all duration-200 min-w-[70px] text-center">
            饮品
          </button>
          <button class="category-btn wechat-btn px-4 py-2 rounded-full bg-white text-dark font-medium shadow-sm hover:shadow-md transition-all duration-200 min-w-[70px] text-center">
            甜点
          </button>
        </div>
      </div>
      
      <!-- 菜品列表 -->
      <div class="grid grid-cols-2 gap-4 animate-fade-in delay-200" id="dishList">
        <!-- 菜品卡片会通过JS动态生成 -->
      </div>
      
      <!-- 空状态提示 (默认隐藏) -->
      <div id="emptyState" class="hidden flex flex-col items-center justify-center py-16 animate-fade-in">
        <div class="w-24 h-24 rounded-full bg-gray-100 flex items-center justify-center mb-4">
          <i class="fa fa-search text-4xl text-muted"></i>
        </div>
        <h3 class="text-lg font-medium text-dark mb-2">暂无匹配菜品</h3>
        <p class="text-muted text-sm text-center max-w-xs">换个分类或搜索关键词试试吧</p>
      </div>
    </main>

    <!-- 购物车底部栏（适配微信+底部安全区） -->
    <div id="cartBar" class="fixed bottom-0 left-0 right-0 bg-white shadow-lg py-3 px-4 flex items-center justify-between z-40 transform translate-y-full transition-transform duration-300 wechat-padding-bottom">
      <div class="flex items-center">
        <span id="cartTotal" class="text-lg font-bold text-dark mr-4">¥0.00</span>
        <span id="cartItemsText" class="text-muted text-sm">0件商品</span>
      </div>
      <button id="checkoutBtn" class="wechat-btn px-6 py-3 bg-primary text-white font-medium rounded-full hover:bg-primary/90 transition-all duration-200 min-w-[110px] text-center">
        去结算
      </button>
    </div>
  </div>

  <!-- 菜品详情弹窗（微信+iOS适配） -->
  <div id="dishModal" class="fixed inset-0 bg-black/50 z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300 wechat-padding-top modal-container">
    <div class="bg-white rounded-2xl w-full max-w-md max-h-[85vh] overflow-y-auto m-4 transform scale-95 transition-transform duration-300 wechat-scroll ios-scroll">
      <div class="relative">
        <img id="modalDishImage" src="" alt="菜品图片" class="w-full h-60 object-cover rounded-t-2xl">
        <button id="closeModalBtn" class="wechat-btn absolute top-4 right-4 w-10 h-10 rounded-full bg-black/50 text-white flex items-center justify-center hover:bg-black/70 transition-all duration-200">
          <i class="fa fa-times"></i>
        </button>
        <button id="modalFavoriteBtn" class="wechat-btn absolute top-4 left-4 w-10 h-10 rounded-full bg-black/50 text-white flex items-center justify-center hover:bg-black/70 transition-all duration-200">
          <i class="fa fa-heart-o"></i>
        </button>
      </div>
      
      <div class="p-5">
        <div class="flex justify-between items-start mb-3">
          <div>
            <h3 id="modalDishName" class="text-xl font-bold text-dark"></h3>
            <p id="modalDishDesc" class="text-muted text-sm mt-1 line-clamp-2"></p>
          </div>
          <span id="modalDishPrice" class="text-primary font-bold"></span>
        </div>
        
        <div class="mt-6 flex items-center justify-between">
          <span class="text-dark font-medium">数量</span>
          <div class="flex items-center border rounded-full overflow-hidden">
            <button id="decreaseBtn" class="wechat-btn w-12 h-12 flex items-center justify-center text-dark hover:bg-gray-100 transition-all duration-200">
              <i class="fa fa-minus text-sm"></i>
            </button>
            <input type="number" id="quantityInput" min="1" value="1" class="w-14 h-12 text-center border-x focus:outline-none text-dark font-medium">
            <button id="increaseBtn" class="wechat-btn w-12 h-12 flex items-center justify-center text-dark hover:bg-gray-100 transition-all duration-200">
              <i class="fa fa-plus text-sm"></i>
            </button>
          </div>
        </div>
        
        <button id="addToCartModalBtn" class="wechat-btn w-full mt-6 py-4 bg-primary text-white font-medium rounded-2xl hover:bg-primary/90 transition-all duration-200">
          加入购物车
        </button>
      </div>
    </div>
  </div>

  <!-- 购物车弹窗（微信+iOS适配） -->
  <div id="cartModal" class="fixed inset-0 bg-black/50 z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300 wechat-padding-top modal-container">
    <div class="bg-white rounded-2xl w-full max-w-md max-h-[85vh] overflow-hidden m-4 transform scale-95 transition-transform duration-300">
      <div class="flex justify-between items-center p-5 border-b">
        <h3 class="text-xl font-bold text-dark">我的购物车</h3>
        <button id="closeCartModalBtn" class="wechat-btn w-10 h-10 rounded-full bg-gray-100 text-dark flex items-center justify-center hover:bg-gray-200 transition-all duration-200">
          <i class="fa fa-times"></i>
        </button>
      </div>
      
      <!-- 购物车为空状态 -->
      <div id="emptyCartState" class="py-16 flex flex-col items-center justify-center">
        <div class="w-20 h-20 rounded-full bg-gray-100 flex items-center justify-center mb-4">
          <i class="fa fa-shopping-cart text-3xl text-muted"></i>
        </div>
        <h4 class="text-lg font-medium text-dark mb-1">购物车是空的</h4>
        <p class="text-muted text-sm">快去添加喜欢的菜品吧~</p>
      </div>
      
      <!-- 购物车列表 (默认隐藏) -->
      <div id="cartItemsList" class="hidden max-h-[60vh] overflow-y-auto wechat-scroll ios-scroll">
        <!-- 购物车项会通过JS动态生成 -->
      </div>
      
      <!-- 购物车底部结算栏 (默认隐藏) -->
      <div id="cartCheckoutBar" class="hidden border-t p-5 wechat-padding-bottom">
        <div class="flex justify-between items-center mb-4">
          <span class="text-dark font-medium">总计:</span>
          <span id="cartModalTotal" class="text-xl font-bold text-primary">¥0.00</span>
        </div>
        <button id="placeOrderBtn" class="wechat-btn w-full py-4 bg-primary text-white font-medium rounded-2xl hover:bg-primary/90 transition-all duration-200">
          提交订单
        </button>
      </div>
    </div>
  </div>

  <!-- 收藏夹弹窗（微信+iOS适配） -->
  <div id="favoriteModal" class="fixed inset-0 bg-black/50 z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300 wechat-padding-top modal-container">
    <div class="bg-white rounded-2xl w-full max-w-md max-h-[85vh] overflow-hidden m-4 transform scale-95 transition-transform duration-300">
      <div class="flex justify-between items-center p-5 border-b">
        <h3 class="text-xl font-bold text-dark">我的收藏</h3>
        <button id="closeFavoriteModalBtn" class="wechat-btn w-10 h-10 rounded-full bg-gray-100 text-dark flex items-center justify-center hover:bg-gray-200 transition-all duration-200">
          <i class="fa fa-times"></i>
        </button>
      </div>
      
      <!-- 收藏夹为空状态 -->
      <div id="emptyFavoriteState" class="py-16 flex flex-col items-center justify-center">
        <div class="w-20 h-20 rounded-full bg-gray-100 flex items-center justify-center mb-4">
          <i class="fa fa-heart-o text-3xl text-muted"></i>
        </div>
        <h4 class="text-lg font-medium text-dark mb-1">还没有收藏菜品</h4>
        <p class="text-muted text-sm">遇到喜欢的菜品可以收藏起来哦~</p>
      </div>
      
      <!-- 收藏夹列表 (默认隐藏) -->
      <div id="favoriteItemsList" class="hidden max-h-[60vh] overflow-y-auto wechat-scroll ios-scroll">
        <!-- 收藏项会通过JS动态生成 -->
      </div>
    </div>
  </div>

  <!-- 订单提交成功弹窗（微信+iOS适配） -->
  <div id="successModal" class="fixed inset-0 bg-black/50 z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300 wechat-padding-top modal-container">
    <div class="bg-white rounded-2xl w-full max-w-md p-6 m-4 text-center transform scale-95 transition-transform duration-300">
      <div class="w-16 h-16 rounded-full bg-green-100 flex items-center justify-center mx-auto mb-4">
        <i class="fa fa-check text-2xl text-green-500"></i>
      </div>
      <h3 class="text-xl font-bold text-dark mb-2">点餐成功！</h3>
      <p class="text-muted text-sm mb-6">想吃的美食马上就来~</p>
      <button id="closeSuccessModalBtn" class="wechat-btn w-full py-4 bg-primary text-white font-medium rounded-2xl hover:bg-primary/90 transition-all duration-200">
        完成
      </button>
    </div>
  </div>

  <!-- 点餐记录页面（微信+iOS适配） -->
  <div id="orderHistoryPage" class="fixed inset-0 bg-white z-50 transform translate-x-full transition-transform duration-300 wechat-padding-top wechat-scroll ios-scroll">
    <div class="container mx-auto px-4 py-20">
      <div class="flex justify-between items-center mb-8">
        <h2 class="text-xl font-bold text-dark">我的点餐记录</h2>
        <button id="backToMainBtn" class="wechat-btn w-10 h-10 rounded-full bg-gray-100 text-dark flex items-center justify-center hover:bg-gray-200 transition-all duration-200">
          <i class="fa fa-arrow-left"></i>
        </button>
      </div>
      
      <!-- 记录为空状态 -->
      <div id="emptyOrderHistory" class="py-16 flex flex-col items-center justify-center">
        <div class="w-20 h-20 rounded-full bg-gray-100 flex items-center justify-center mb-4">
          <i class="fa fa-history text-3xl text-muted"></i>
        </div>
        <h4 class="text-lg font-medium text-dark mb-1">暂无点餐记录</h4>
        <p class="text-muted text-sm">快去下单美食吧~</p>
      </div>
      
      <!-- 点餐记录列表 (默认隐藏) -->
      <div id="orderHistoryList" class="hidden space-y-4">
        <!-- 订单记录会通过JS动态生成 -->
      </div>
    </div>
  </div>

  <script>
    // 模拟菜品数据
    const dishes = [
      {
        id: 1,
        name: "香辣小龙虾",
        price: 88.00,
        description: "精选鲜活小龙虾，配以秘制香辣酱汁，鲜香麻辣，回味无穷",
        image: "https://picsum.photos/id/292/400/300",
        category: "dish",
        tags: ["推荐", "招牌"],
        rating: 4.8
      },
      {
        id: 2,
        name: "黯然销魂饭",
        price: 38.00,
        description: "金黄流心荷包蛋，配上香嫩叉烧，淋上秘制酱汁",
        image: "https://picsum.photos/id/1080/400/300",
        category: "main",
        tags: ["主食", "推荐"],
        rating: 4.7
      },
      {
        id: 3,
        name: "冰镇酸梅汤",
        price: 12.00,
        description: "手工熬制，酸甜可口，消暑解腻",
        image: "https://picsum.photos/id/225/400/300",
        category: "drink",
        tags: ["饮品", "清热"],
        rating: 4.5
      },
      {
        id: 4,
        name: "提拉米苏",
        price: 28.00,
        description: "进口马斯卡彭奶酪，搭配浓缩咖啡与朗姆酒，口感丰富",
        image: "https://picsum.photos/id/291/400/300",
        category: "dessert",
        tags: ["甜点", "人气"],
        rating: 4.9
      },
      {
        id: 5,
        name: "招牌烤鸡",
        price: 68.00,
        description: "整鸡慢烤，外皮酥脆，肉质鲜嫩多汁",
        image: "https://picsum.photos/id/1060/400/300",
        category: "dish",
        tags: ["推荐", "招牌"],
        rating: 4.8
      },
      {
        id: 6,
        name: "海鲜意面",
        price: 42.00,
        description: "新鲜海鲜搭配手工意面，淋上番茄海鲜酱汁",
        image: "https://picsum.photos/id/271/400/300",
        category: "main",
        tags: ["主食", "西式"],
        rating: 4.6
      },
      {
        id: 7,
        name: "芒果布丁",
        price: 18.00,
        description: "新鲜芒果制作，口感顺滑，果香浓郁",
        image: "https://picsum.photos/id/175/400/300",
        category: "dessert",
        tags: ["甜点", "清爽"],
        rating: 4.4
      },
      {
        id: 8,
        name: "招牌沙拉",
        price: 26.00,
        description: "新鲜时蔬搭配特制沙拉酱，健康低脂",
        image: "https://picsum.photos/id/139/400/300",
        category: "dish",
        tags: ["健康", "素食"],
        rating: 4.3
      },
      {
        id: 9,
        name: "芝士焗红薯",
        price: 16.00,
        description: "香甜红薯搭配香浓芝士，焗烤至金黄拉丝",
        image: "https://picsum.photos/id/229/400/300",
        category: "dessert",
        tags: ["甜点", "芝士控"],
        rating: 4.7
      },
      {
        id: 10,
        name: "鲜榨西瓜汁",
        price: 15.00,
        description: "新鲜西瓜现榨，无添加，清甜解渴",
        image: "https://picsum.photos/id/102/400/300",
        category: "drink",
        tags: ["饮品", "鲜榨"],
        rating: 4.6
      },
      {
        id: 11,
        name: "宫保鸡丁",
        price: 36.00,
        description: "鲜嫩鸡肉搭配花生、干辣椒，咸香微辣",
        image: "https://picsum.photos/id/488/400/300",
        category: "dish",
        tags: ["经典", "下饭"],
        rating: 4.5
      },
      {
        id: 12,
        name: "牛肉面",
        price: 28.00,
        description: "手工拉面搭配大块牛肉，汤鲜味美",
        image: "https://picsum.photos/id/312/400/300",
        category: "main",
        tags: ["主食", "暖胃"],
        rating: 4.6
      }
    ];
    
    // 检测是否在微信内
    function isWeChat() {
      const ua = window.navigator.userAgent.toLowerCase();
      return ua.indexOf('micromessenger') !== -1;
    }
    
    // 初始化本地存储数据（微信+iOS兼容）
    function getLocalStorage(key, defaultValue = []) {
      try {
        // 微信环境下特殊处理
        if (isWeChat()) {
          const value = localStorage.getItem(key);
          return value ? JSON.parse(value) : defaultValue;
        }
        // iOS环境
        const value = localStorage.getItem(key);
        return value ? JSON.parse(value) : defaultValue;
      } catch (e) {
        // 处理隐私模式下localStorage不可用的情况
        console.warn('LocalStorage不可用，使用临时存储', e);
        return defaultValue;
      }
    }
    
    function setLocalStorage(key, value) {
      try {
        localStorage.setItem(key, JSON.stringify(value));
      } catch (e) {
        // 静默失败，不影响使用
        console.warn('LocalStorage存储失败', e);
      }
    }
    
    // 微信环境变量
    const isWeChatEnv = isWeChat();
    let cart = getLocalStorage('wechatIosCart');
    let favorites = getLocalStorage('wechatIosFavorites');
    let orderHistory = getLocalStorage('wechatIosOrderHistory');
    
    // DOM 元素
    const dishListEl = document.getElementById('dishList');
    const cartCountEl = document.getElementById('cartCount');
    const cartBarEl = document.getElementById('cartBar');
    const cartTotalEl = document.getElementById('cartTotal');
    const cartItemsTextEl = document.getElementById('cartItemsText');
    const dishModalEl = document.getElementById('dishModal');
    const cartModalEl = document.getElementById('cartModal');
    const favoriteModalEl = document.getElementById('favoriteModal');
    const successModalEl = document.getElementById('successModal');
    const orderHistoryPageEl = document.getElementById('orderHistoryPage');
    const emptyStateEl = document.getElementById('emptyState');
    const emptyCartStateEl = document.getElementById('emptyCartState');
    const cartItemsListEl = document.getElementById('cartItemsList');
    const cartCheckoutBarEl = document.getElementById('cartCheckoutBar');
    const cartModalTotalEl = document.getElementById('cartModalTotal');
    const placeOrderBtnEl = document.getElementById('placeOrderBtn');
    const emptyFavoriteStateEl = document.getElementById('emptyFavoriteState');
    const favoriteItemsListEl = document.getElementById('favoriteItemsList');
    const emptyOrderHistoryEl = document.getElementById('emptyOrderHistory');
    const orderHistoryListEl = document.getElementById('orderHistoryList');
    const searchInputEl = document.getElementById('searchInput');
    const historyBtnEl = document.getElementById('historyBtn');
    const backToMainBtnEl = document.getElementById('backToMainBtn');
    const mainScrollContainer = document.querySelector('.main-scroll-container');
    
    // 格式化日期时间
    function formatDateTime(date) {
      const year = date.getFullYear();
      const month = String(date.getMonth() + 1).padStart(2, '0');
      const day = String(date.getDate()).padStart(2, '0');
      const hour = String(date.getHours()).padStart(2, '0');
      const minute = String(date.getMinutes()).padStart(2, '0');
      return `${year}-${month}-${day} ${hour}:${minute}`;
    }
    
    // 微信分享配置（可选）
    function configWeChatShare() {
      if (!isWeChatEnv) return;
      
      // 这里需要后端配合获取签名，前端仅做演示
      wx.config({
        debug: false,
        appId: '', // 请填写你的公众号appId
        timestamp: new Date().getTime(),
        nonceStr: Math.random().toString(36).substr(2, 15),
        signature: '', // 请通过后端接口获取
        jsApiList: ['onMenuShareTimeline', 'onMenuShareAppMessage', 'hideAllNonBaseMenuItem']
      });
      
      wx.ready(function() {
        // 隐藏不需要的菜单
        wx.hideAllNonBaseMenuItem();
        
        // 配置分享信息
        const shareData = {
          title: '我的点餐 - 个人专属点菜工具',
          desc: '轻松管理你的点餐需求，收藏喜欢的菜品',
          link: window.location.href,
          imgUrl: 'https://picsum.photos/id/292/200/200',
          success: function() {
            // 分享成功回调
          },
          cancel: function() {
            // 分享取消回调
          }
        };
        
        wx.onMenuShareTimeline(shareData);
        wx.onMenuShareAppMessage(shareData);
      });
    }
    
    // 渲染菜品列表（微信+iOS优化）
    function renderDishes(category = 'all', searchKeyword = '') {
      dishListEl.innerHTML = '';
      
      // 过滤菜品
      let filteredDishes = category === 'all' 
        ? dishes 
        : dishes.filter(dish => dish.category === category);
      
      // 搜索过滤
      if (searchKeyword) {
        const keyword = searchKeyword.toLowerCase();
        filteredDishes = filteredDishes.filter(dish => 
          dish.name.toLowerCase().includes(keyword) || 
          dish.description.toLowerCase().includes(keyword) ||
          dish.tags.some(tag => tag.toLowerCase().includes(keyword))
        );
      }
      
      // 显示空状态
      if (filteredDishes.length === 0) {
        emptyStateEl.classList.remove('hidden');
        return;
      }
      
      // 隐藏空状态
      emptyStateEl.classList.add('hidden');
      
      // 渲染菜品卡片（微信+iOS风格）
      filteredDishes.forEach((dish, index) => {
        const isFavorite = favorites.includes(dish.id);
        const dishCard = document.createElement('div');
        dishCard.className = 'bg-white rounded-2xl shadow-card hover:shadow-card-hover overflow-hidden transition-all duration-300 transform hover:-translate-y-1 animate-slide-up ios-touch wechat-touch';
        dishCard.style.animationDelay = `${index * 50}ms`;
        dishCard.innerHTML = `
          <div class="relative">
            <img src="${dish.image}" alt="${dish.name}" class="w-full h-44 object-cover rounded-t-2xl">
            ${dish.tags.map(tag => `
              <span class="absolute top-3 left-3 bg-primary/90 text-white text-xs px-2 py-1 rounded-full">${tag}</span>
            `).join('')}
            <div class="absolute top-3 right-3 bg-white/90 text-primary text-xs px-2 py-1 rounded-full flex items-center">
              <i class="fa fa-star mr-1"></i> ${dish.rating}
            </div>
            <button class="favorite-btn wechat-btn absolute top-3 right-18 w-9 h-9 rounded-full bg-white/90 ${isFavorite ? 'text-red-500 active' : 'text-muted'} flex items-center justify-center hover:text-red-500 transition-all duration-200" data-id="${dish.id}">
              <i class="fa ${isFavorite ? 'fa-heart' : 'fa-heart-o'}"></i>
            </button>
          </div>
          <div class="p-4">
            <h3 class="font-bold text-dark line-clamp-1 mb-1 text-base">${dish.name}</h3>
            <p class="text-muted text-xs line-clamp-2 mb-3">${dish.description}</p>
            <div class="flex justify-between items-center">
              <span class="text-primary font-bold text-base">¥${dish.price.toFixed(2)}</span>
              <button class="add-to-cart-btn wechat-btn w-10 h-10 rounded-full bg-primary/10 text-primary flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-200" data-id="${dish.id}">
                <i class="fa fa-plus"></i>
              </button>
            </div>
          </div>
        `;
        
        // 点击菜品卡片打开详情
        dishCard.addEventListener('click', (e) => {
          if (!e.target.closest('.add-to-cart-btn') && !e.target.closest('.favorite-btn')) {
            openDishModal(dish);
          }
        });
        
        // 快速添加到购物车
        dishCard.querySelector('.add-to-cart-btn').addEventListener('click', (e) => {
          e.stopPropagation();
          addToCart(dish.id, 1);
        });
        
        // 收藏/取消收藏
        dishCard.querySelector('.favorite-btn').addEventListener('click', (e) => {
          e.stopPropagation();
          toggleFavorite(dish.id, e.target.closest('.favorite-btn'));
        });
        
        dishListEl.appendChild(dishCard);
      });
    }
    
    // 打开菜品详情弹窗（微信优化）
    function openDishModal(dish) {
      const isFavorite = favorites.includes(dish.id);
      
      document.getElementById('modalDishImage').src = dish.image;
      document.getElementById('modalDishName').textContent = dish.name;
      document.getElementById('modalDishDesc').textContent = dish.description;
      document.getElementById('modalDishPrice').textContent = `¥${dish.price.toFixed(2)}`;
      
      // 设置收藏按钮状态
      const modalFavoriteBtn = document.getElementById('modalFavoriteBtn');
      modalFavoriteBtn.innerHTML = `<i class="fa ${isFavorite ? 'fa-heart text-red-500' : 'fa-heart-o'}"></i>`;
      modalFavoriteBtn.dataset.id = dish.id;
      modalFavoriteBtn.dataset.isFavorite = isFavorite ? 'true' : 'false';
      
      // 重置数量输入
      document.getElementById('quantityInput').value = 1;
      
      // 存储当前选中的菜品ID
      dishModalEl.dataset.dishId = dish.id;
      
      // 显示弹窗，禁止背景滚动
      document.body.classList.add('modal-open');
      dishModalEl.classList.remove('hidden');
      
      // 微信环境下禁止页面滚动
      if (isWeChatEnv) {
        mainScrollContainer.style.overflow = 'hidden';
      }
      
      setTimeout(() => {
        dishModalEl.classList.add('opacity-100');
        dishModalEl.querySelector('div').classList.add('scale-100');
      }, 10);
    }
    
    // 关闭弹窗通用函数（微信优化）
    function closeModal(modalEl) {
      modalEl.classList.remove('opacity-100');
      modalEl.querySelector('div').classList.remove('scale-100');
      
      setTimeout(() => {
        modalEl.classList.add('hidden');
        document.body.classList.remove('modal-open');
        
        // 恢复滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'auto';
        }
      }, 300);
    }
    
    // 添加到购物车
    function addToCart(dishId, quantity) {
      const dish = dishes.find(item => item.id === dishId);
      if (!dish) return;
      
      // 检查购物车中是否已有该菜品
      const existingItemIndex = cart.findIndex(item => item.id === dishId);
      
      if (existingItemIndex > -1) {
        // 已存在，更新数量
        cart[existingItemIndex].quantity += quantity;
      } else {
        // 不存在，添加新项
        cart.push({
          id: dish.id,
          name: dish.name,
          price: dish.price,
          image: dish.image,
          quantity: quantity
        });
      }
      
      // 保存到本地存储
      setLocalStorage('wechatIosCart', cart);
      
      // 更新UI
      updateCartUI();
      
      // 显示添加成功动画
      showAddToCartAnimation();
    }
    
    // 更新购物车UI
    function updateCartUI() {
      const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
      const totalPrice = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
      
      // 更新购物车计数
      cartCountEl.textContent = totalItems;
      
      // 更新底部购物车栏
      if (totalItems > 0) {
        cartBarEl.classList.remove('translate-y-full');
        cartTotalEl.textContent = `¥${totalPrice.toFixed(2)}`;
        cartItemsTextEl.textContent = `${totalItems}件商品`;
      } else {
        cartBarEl.classList.add('translate-y-full');
      }
      
      // 更新购物车弹窗
      updateCartModal();
      
      // 更新订单按钮状态
      placeOrderBtnEl.disabled = totalItems === 0;
    }
    
    // 更新购物车弹窗
    function updateCartModal() {
      const totalItems = cart.reduce((total, item) => total + item.quantity, 0);
      const totalPrice = cart.reduce((total, item) => total + (item.price * item.quantity), 0);
      
      if (totalItems === 0) {
        // 购物车为空
        emptyCartStateEl.classList.remove('hidden');
        cartItemsListEl.classList.add('hidden');
        cartCheckoutBarEl.classList.add('hidden');
      } else {
        // 购物车有商品
        emptyCartStateEl.classList.add('hidden');
        cartItemsListEl.classList.remove('hidden');
        cartCheckoutBarEl.classList.remove('hidden');
        
        // 更新购物车列表
        cartItemsListEl.innerHTML = '';
        
        cart.forEach((item, index) => {
          const cartItem = document.createElement('div');
          cartItem.className = 'flex items-center p-5 border-b last:border-b-0 animate-fade-in';
          cartItem.style.animationDelay = `${index * 100}ms`;
          cartItem.innerHTML = `
            <img src="${item.image}" alt="${item.name}" class="w-18 h-18 rounded-lg object-cover mr-4">
            <div class="flex-1 min-w-0">
              <h4 class="font-medium text-dark line-clamp-1">${item.name}</h4>
              <p class="text-primary font-bold text-sm mt-1">¥${item.price.toFixed(2)}</p>
            </div>
            <div class="flex items-center border rounded-full overflow-hidden">
              <button class="decrease-cart-item wechat-btn w-10 h-10 flex items-center justify-center text-dark hover:bg-gray-100 transition-all duration-200" data-id="${item.id}">
                <i class="fa fa-minus text-xs"></i>
              </button>
              <span class="w-12 h-10 text-center text-dark font-medium">${item.quantity}</span>
              <button class="increase-cart-item wechat-btn w-10 h-10 flex items-center justify-center text-dark hover:bg-gray-100 transition-all duration-200" data-id="${item.id}">
                <i class="fa fa-plus text-xs"></i>
              </button>
            </div>
            <button class="remove-cart-item wechat-btn ml-3 text-muted hover:text-red-500 transition-all duration-200" data-id="${item.id}">
              <i class="fa fa-trash"></i>
            </button>
          `;
          
          cartItemsListEl.appendChild(cartItem);
        });
        
        // 更新总计
        cartModalTotalEl.textContent = `¥${totalPrice.toFixed(2)}`;
      }
    }
    
    // 显示添加到购物车动画（微信优化）
    function showAddToCartAnimation() {
      const cartBtn = document.getElementById('cartBtn');
      const cartBtnRect = cartBtn.getBoundingClientRect();
      
      // 创建动画元素
      const animationEl = document.createElement('div');
      animationEl.className = 'fixed w-10 h-10 bg-primary/80 text-white rounded-full flex items-center justify-center z-50 wechat-btn';
      animationEl.innerHTML = '<i class="fa fa-check"></i>';
      animationEl.style.left = `${cartBtnRect.left + cartBtnRect.width/2 - 20}px`;
      animationEl.style.top = `${cartBtnRect.top + cartBtnRect.height/2 - 20}px`;
      animationEl.style.transform = 'scale(0)';
      
      document.body.appendChild(animationEl);
      
      // 执行动画
      setTimeout(() => {
        animationEl.style.transition = 'all 0.5s cubic-bezier(0.2, 0.8, 0.2, 1)';
        animationEl.style.transform = 'scale(1)';
        animationEl.style.opacity = '0';
        
        // 购物车按钮缩放动画
        cartBtn.classList.add('animate-pulse-slow');
        
        setTimeout(() => {
          document.body.removeChild(animationEl);
          cartBtn.classList.remove('animate-pulse-slow');
        }, 500);
      }, 10);
    }
    
    // 切换收藏状态
    function toggleFavorite(dishId, btnEl = null) {
      const index = favorites.findIndex(id => id === dishId);
      
      if (index > -1) {
        // 取消收藏
        favorites.splice(index, 1);
        if (btnEl) {
          btnEl.innerHTML = '<i class="fa fa-heart-o"></i>';
          btnEl.classList.remove('text-red-500', 'active');
          btnEl.classList.add('text-muted');
        }
      } else {
        // 添加收藏
        favorites.push(dishId);
        if (btnEl) {
          btnEl.innerHTML = '<i class="fa fa-heart"></i>';
          btnEl.classList.add('text-red-500', 'active');
          btnEl.classList.remove('text-muted');
        }
      }
      
      // 保存到本地存储
      setLocalStorage('wechatIosFavorites', favorites);
      
      // 更新收藏夹弹窗
      updateFavoriteModal();
    }
    
    // 更新收藏夹弹窗
    function updateFavoriteModal() {
      if (favorites.length === 0) {
        // 收藏夹为空
        emptyFavoriteStateEl.classList.remove('hidden');
        favoriteItemsListEl.classList.add('hidden');
      } else {
        // 收藏夹有商品
        emptyFavoriteStateEl.classList.add('hidden');
        favoriteItemsListEl.classList.remove('hidden');
        
        // 更新收藏夹列表
        favoriteItemsListEl.innerHTML = '';
        
        favorites.forEach((dishId, index) => {
          const dish = dishes.find(item => item.id === dishId);
          if (!dish) return;
          
          const favoriteItem = document.createElement('div');
          favoriteItem.className = 'flex items-center p-5 border-b last:border-b-0 animate-fade-in';
          favoriteItem.style.animationDelay = `${index * 100}ms`;
          favoriteItem.innerHTML = `
            <img src="${dish.image}" alt="${dish.name}" class="w-18 h-18 rounded-lg object-cover mr-4">
            <div class="flex-1 min-w-0">
              <h4 class="font-medium text-dark line-clamp-1">${dish.name}</h4>
              <p class="text-muted text-sm line-clamp-1 mt-1">${dish.description}</p>
              <p class="text-primary font-bold text-sm mt-1">¥${dish.price.toFixed(2)}</p>
            </div>
            <div class="flex items-center space-x-3">
              <button class="add-to-cart-from-favorite wechat-btn w-10 h-10 rounded-full bg-primary/10 text-primary flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-200" data-id="${dish.id}">
                <i class="fa fa-plus"></i>
              </button>
              <button class="remove-from-favorite wechat-btn text-muted hover:text-red-500 transition-all duration-200" data-id="${dish.id}">
                <i class="fa fa-trash"></i>
              </button>
            </div>
          `;
          
          favoriteItemsListEl.appendChild(favoriteItem);
        });
      }
    }
    
    // 更新点餐记录
    function updateOrderHistory() {
      if (orderHistory.length === 0) {
        // 无点餐记录
        emptyOrderHistoryEl.classList.remove('hidden');
        orderHistoryListEl.classList.add('hidden');
      } else {
        // 有点餐记录
        emptyOrderHistoryEl.classList.add('hidden');
        orderHistoryListEl.classList.remove('hidden');
        
        // 按时间倒序排序
        const sortedHistory = [...orderHistory].sort((a, b) => new Date(b.time) - new Date(a.time));
        
        // 更新点餐记录列表
        orderHistoryListEl.innerHTML = '';
        
        sortedHistory.forEach((order, index) => {
          const orderItem = document.createElement('div');
          orderItem.className = 'bg-white rounded-2xl shadow-card p-5 animate-fade-in';
          orderItem.style.animationDelay = `${index * 100}ms`;
          
          // 构建商品列表HTML
          let itemsHtml = '';
          order.items.forEach(item => {
            itemsHtml += `
              <div class="flex justify-between items-center py-2 border-b last:border-b-0">
                <span class="text-dark text-sm">${item.name} x${item.quantity}</span>
                <span class="text-primary font-medium text-sm">¥${(item.price * item.quantity).toFixed(2)}</span>
              </div>
            `;
          });
          
          orderItem.innerHTML = `
            <div class="flex justify-between items-center mb-4">
              <h4 class="font-medium text-dark">订单 #${order.id}</h4>
              <span class="text-xs bg-green-100 text-green-600 px-2 py-1 rounded-full">已完成</span>
            </div>
            <div class="mb-4">
              ${itemsHtml}
            </div>
            <div class="flex justify-between items-center pt-4 border-t">
              <span class="text-muted text-sm">${order.time}</span>
              <span class="text-primary font-bold">总计: ¥${order.totalPrice.toFixed(2)}</span>
            </div>
          `;
          
          orderHistoryListEl.appendChild(orderItem);
        });
      }
    }
    
    // 提交订单
    function placeOrder() {
      // 创建新订单
      const newOrder = {
        id: Date.now().toString().slice(-8), // 生成8位订单号
        time: formatDateTime(new Date()),
        items: [...cart],
        totalPrice: cart.reduce((total, item) => total + (item.price * item.quantity), 0)
      };
      
      // 添加到订单历史
      orderHistory.push(newOrder);
      
      // 保存到本地存储
      setLocalStorage('wechatIosOrderHistory', orderHistory);
      
      // 清空购物车
      cart = [];
      setLocalStorage('wechatIosCart', cart);
      
      // 关闭购物车弹窗
      closeModal(cartModalEl);
      
      // 显示成功弹窗
      setTimeout(() => {
        successModalEl.classList.remove('hidden');
        
        // 微信环境下禁止页面滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'hidden';
        }
        
        setTimeout(() => {
          successModalEl.classList.add('opacity-100');
          successModalEl.querySelector('div').classList.add('scale-100');
        }, 10);
      }, 300);
      
      // 更新UI
      updateCartUI();
      updateOrderHistory();
    }
    
    // 显示/隐藏点餐记录页面
    function toggleOrderHistoryPage() {
      if (orderHistoryPageEl.classList.contains('translate-x-full')) {
        // 显示记录页面
        updateOrderHistory();
        orderHistoryPageEl.classList.remove('translate-x-full');
        
        // 微信环境下禁止主容器滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'hidden';
        }
      } else {
        // 隐藏记录页面
        orderHistoryPageEl.classList.add('translate-x-full');
        
        // 恢复滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'auto';
        }
      }
    }
    
    // 处理微信返回按钮
    function handleWeChatBackButton() {
      if (!isWeChatEnv) return;
      
      // 监听微信返回按钮
      pushHistory();
      window.addEventListener("popstate", function(e) {
        // 弹窗打开时，关闭弹窗
        if (!dishModalEl.classList.contains('hidden')) {
          closeModal(dishModalEl);
          pushHistory();
        } else if (!cartModalEl.classList.contains('hidden')) {
          closeModal(cartModalEl);
          pushHistory();
        } else if (!favoriteModalEl.classList.contains('hidden')) {
          closeModal(favoriteModalEl);
          pushHistory();
        } else if (!orderHistoryPageEl.classList.contains('translate-x-full')) {
          toggleOrderHistoryPage();
          pushHistory();
        } else {
          // 否则提示是否退出
          wx.showModal({
            title: '提示',
            content: '确定要退出我的点餐吗？',
            success: function(res) {
              if (res.confirm) {
                // 退出页面
                WeixinJSBridge.invoke("closeWindow");
              } else {
                pushHistory();
              }
            }
          });
        }
      }, false);
      
      function pushHistory() {
        const state = {
          title: "我的点餐",
          url: "#"
        };
        window.history.pushState(state, state.title, state.url);
      }
    }
    
    // 初始化页面（微信+iOS优化）
    function init() {
      // 微信环境初始化
      if (isWeChatEnv) {
        console.log('微信环境检测成功，开始适配');
        
        // 配置微信分享
        configWeChatShare();
        
        // 处理微信返回按钮
        document.addEventListener('WeixinJSBridgeReady', function() {
          handleWeChatBackButton();
        }, false);
        
        // 修复微信滚动问题
        mainScrollContainer.addEventListener('touchmove', function(e) {
          e.stopPropagation();
        }, { passive: true });
      }
      
      // 适配iOS Safari的滚动行为
      document.addEventListener('touchmove', function(e) {
        if (document.body.classList.contains('modal-open')) {
          e.preventDefault();
        }
      }, { passive: false });
      
      // 渲染菜品列表
      renderDishes();
      
      // 更新购物车UI
      updateCartUI();
      
      // 更新收藏夹弹窗
      updateFavoriteModal();
      
      // 更新点餐记录
      updateOrderHistory();
      
      // 监听滚动事件，改变导航栏样式
      mainScrollContainer.addEventListener('scroll', () => {
        const header = document.getElementById('header');
        if (mainScrollContainer.scrollTop > 10) {
          header.classList.add('py-2', 'shadow');
          header.classList.remove('py-3', 'shadow-sm');
        } else {
          header.classList.add('py-3', 'shadow-sm');
          header.classList.remove('py-2', 'shadow');
        }
      });
      
      // 分类按钮点击事件
      document.querySelectorAll('.category-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          // 移除所有分类按钮的选中状态
          document.querySelectorAll('.category-btn').forEach(b => {
            b.classList.remove('bg-primary', 'text-white');
            b.classList.add('bg-white', 'text-dark', 'shadow-sm');
          });
          
          // 设置当前分类按钮的选中状态
          btn.classList.remove('bg-white', 'text-dark', 'shadow-sm');
          btn.classList.add('bg-primary', 'text-white');
          
          // 渲染对应分类的菜品
          renderDishes(btn.dataset.category, searchInputEl.value.trim());
        });
      });
      
      // 搜索功能（微信+iOS优化）
      searchInputEl.addEventListener('input', (e) => {
        const keyword = e.target.value.trim();
        const activeCategory = document.querySelector('.category-btn.active').dataset.category;
        renderDishes(activeCategory, keyword);
      });
      
      // 搜索框聚焦/失焦样式
      searchInputEl.addEventListener('focus', () => {
        searchInputEl.classList.add('bg-white');
        searchInputEl.classList.remove('bg-gray-50');
      });
      
      searchInputEl.addEventListener('blur', () => {
        if (!searchInputEl.value.trim()) {
          searchInputEl.classList.add('bg-gray-50');
          searchInputEl.classList.remove('bg-white');
        }
      });
      
      // 打开购物车弹窗
      document.getElementById('cartBtn').addEventListener('click', () => {
        // 微信环境下禁止页面滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'hidden';
        }
        
        cartModalEl.classList.remove('hidden');
        setTimeout(() => {
          cartModalEl.classList.add('opacity-100');
          cartModalEl.querySelector('div').classList.add('scale-100');
        }, 10);
        
        document.body.classList.add('modal-open');
      });
      
      // 关闭购物车弹窗
      document.getElementById('closeCartModalBtn').addEventListener('click', () => {
        closeModal(cartModalEl);
      });
      
      // 打开收藏夹弹窗
      document.getElementById('favoriteBtn').addEventListener('click', () => {
        updateFavoriteModal(); // 确保数据最新
        
        // 微信环境下禁止页面滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'hidden';
        }
        
        favoriteModalEl.classList.remove('hidden');
        setTimeout(() => {
          favoriteModalEl.classList.add('opacity-100');
          favoriteModalEl.querySelector('div').classList.add('scale-100');
        }, 10);
        
        document.body.classList.add('modal-open');
      });
      
      // 关闭收藏夹弹窗
      document.getElementById('closeFavoriteModalBtn').addEventListener('click', () => {
        closeModal(favoriteModalEl);
      });
      
      // 打开/关闭点餐记录
      historyBtnEl.addEventListener('click', toggleOrderHistoryPage);
      backToMainBtnEl.addEventListener('click', toggleOrderHistoryPage);
      
      // 关闭菜品详情弹窗
      document.getElementById('closeModalBtn').addEventListener('click', () => {
        closeModal(dishModalEl);
      });
      
      // 菜品详情弹窗 - 收藏按钮
      document.getElementById('modalFavoriteBtn').addEventListener('click', (e) => {
        const dishId = parseInt(e.target.closest('button').dataset.id);
        const isFavorite = e.target.closest('button').dataset.isFavorite === 'true';
        
        toggleFavorite(dishId);
        
        // 更新按钮状态
        if (isFavorite) {
          e.target.closest('button').innerHTML = '<i class="fa fa-heart-o"></i>';
          e.target.closest('button').dataset.isFavorite = 'false';
        } else {
          e.target.closest('button').innerHTML = '<i class="fa fa-heart text-red-500"></i>';
          e.target.closest('button').dataset.isFavorite = 'true';
        }
        
        // 更新菜品卡片上的收藏按钮状态
        const dishCardFavoriteBtn = document.querySelector(`.favorite-btn[data-id="${dishId}"]`);
        if (dishCardFavoriteBtn) {
          if (isFavorite) {
            dishCardFavoriteBtn.innerHTML = '<i class="fa fa-heart-o"></i>';
            dishCardFavoriteBtn.classList.remove('text-red-500', 'active');
            dishCardFavoriteBtn.classList.add('text-muted');
          } else {
            dishCardFavoriteBtn.innerHTML = '<i class="fa fa-heart"></i>';
            dishCardFavoriteBtn.classList.add('text-red-500', 'active');
            dishCardFavoriteBtn.classList.remove('text-muted');
          }
        }
      });
      
      // 菜品详情弹窗 - 增加数量
      document.getElementById('increaseBtn').addEventListener('click', () => {
        const input = document.getElementById('quantityInput');
        input.value = parseInt(input.value) + 1;
      });
      
      // 菜品详情弹窗 - 减少数量
      document.getElementById('decreaseBtn').addEventListener('click', () => {
        const input = document.getElementById('quantityInput');
        if (parseInt(input.value) > 1) {
          input.value = parseInt(input.value) - 1;
        }
      });
      
      // 数量输入框变化监听
      document.getElementById('quantityInput').addEventListener('change', (e) => {
        let value = parseInt(e.target.value);
        if (isNaN(value) || value < 1) {
          e.target.value = 1;
        }
      });
      
      // 菜品详情弹窗 - 添加到购物车
      document.getElementById('addToCartModalBtn').addEventListener('click', () => {
        const dishId = parseInt(dishModalEl.dataset.dishId);
        const quantity = parseInt(document.getElementById('quantityInput').value);
        
        addToCart(dishId, quantity);
        closeModal(dishModalEl);
      });
      
      // 购物车项 - 增加数量
      cartItemsListEl.addEventListener('click', (e) => {
        const increaseBtn = e.target.closest('.increase-cart-item');
        if (increaseBtn) {
          const dishId = parseInt(increaseBtn.dataset.id);
          addToCart(dishId, 1);
        }
        
        // 减少数量
        const decreaseBtn = e.target.closest('.decrease-cart-item');
        if (decreaseBtn) {
          const dishId = parseInt(decreaseBtn.dataset.id);
          const itemIndex = cart.findIndex(item => item.id === dishId);
          
          if (itemIndex > -1) {
            if (cart[itemIndex].quantity > 1) {
              cart[itemIndex].quantity -= 1;
            } else {
              cart.splice(itemIndex, 1);
            }
            
            setLocalStorage('wechatIosCart', cart);
            updateCartUI();
          }
        }
        
        // 删除商品
        const removeBtn = e.target.closest('.remove-cart-item');
        if (removeBtn) {
          const dishId = parseInt(removeBtn.dataset.id);
          const itemIndex = cart.findIndex(item => item.id === dishId);
          
          if (itemIndex > -1) {
            cart.splice(itemIndex, 1);
            setLocalStorage('wechatIosCart', cart);
            updateCartUI();
          }
        }
      });
      
      // 收藏夹 - 添加到购物车
      favoriteItemsListEl.addEventListener('click', (e) => {
        const addToCartBtn = e.target.closest('.add-to-cart-from-favorite');
        if (addToCartBtn) {
          const dishId = parseInt(addToCartBtn.dataset.id);
          addToCart(dishId, 1);
          showAddToCartAnimation();
        }
        
        // 从收藏夹移除
        const removeFromFavoriteBtn = e.target.closest('.remove-from-favorite');
        if (removeFromFavoriteBtn) {
          const dishId = parseInt(removeFromFavoriteBtn.dataset.id);
          toggleFavorite(dishId);
          
          // 更新菜品卡片上的收藏按钮状态
          const dishCardFavoriteBtn = document.querySelector(`.favorite-btn[data-id="${dishId}"]`);
          if (dishCardFavoriteBtn) {
            dishCardFavoriteBtn.innerHTML = '<i class="fa fa-heart-o"></i>';
            dishCardFavoriteBtn.classList.remove('text-red-500', 'active');
            dishCardFavoriteBtn.classList.add('text-muted');
          }
        }
      });
      
      // 去结算按钮 - 打开购物车弹窗
      document.getElementById('checkoutBtn').addEventListener('click', () => {
        // 微信环境下禁止页面滚动
        if (isWeChatEnv) {
          mainScrollContainer.style.overflow = 'hidden';
        }
        
        cartModalEl.classList.remove('hidden');
        setTimeout(() => {
          cartModalEl.classList.add('opacity-100');
          cartModalEl.querySelector('div').classList.add('scale-100');
        }, 10);
        
        document.body.classList.add('modal-open');
      });
      
      // 提交订单按钮
      placeOrderBtnEl.addEventListener('click', placeOrder);
      
      // 关闭成功弹窗
      document.getElementById('closeSuccessModalBtn').addEventListener('click', () => {
        closeModal(successModalEl);
      });
      
      // 点击弹窗背景关闭弹窗
      [dishModalEl, cartModalEl, favoriteModalEl, successModalEl].forEach(modal => {
        modal.addEventListener('click', (e) => {
          if (e.target === modal) {
            closeModal(modal);
          }
        });
      });
      
      // 初始化历史记录状态
      if (isWeChatEnv) {
        setTimeout(() => {
          pushHistory();
        }, 100);
        
        function pushHistory() {
          const state = {
            title: "我的点餐",
            url: "#"
          };
          window.history.pushState(state, state.title, state.url);
        }
      }
    }
    
    // 页面加载完成后初始化
    document.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
