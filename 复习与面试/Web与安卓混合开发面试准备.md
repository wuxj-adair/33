# Web与安卓混合开发面试准备指南

## 目录
1. [混合开发基础概念](#混合开发基础概念)
2. [WebView技术核心](#webview技术核心)
3. [主流混合开发框架](#主流混合开发框架)
4. [JavaScript与原生通信](#javascript与原生通信)
5. [原生功能调用](#原生功能调用)
6. [性能优化策略](#性能优化策略)
7. [安全防护](#安全防护)
8. [调试与测试](#调试与测试)
9. [实际项目应用](#实际项目应用)
10. [综合应用题](#综合应用题)

---

## 混合开发基础概念

### Q1: 什么是混合开发？它与原生开发、Web开发有什么区别？

**答案：**
混合开发(Hybrid Development)是结合Web技术和原生技术的跨平台开发方式，通过WebView容器运行Web应用，同时调用原生API实现完整的移动应用功能。

**三种开发方式对比：**

| 特性 | 原生开发 | Web开发 | 混合开发 |
|------|----------|---------|----------|
| 性能 | 最优 | 一般 | 良好 |
| 开发成本 | 高 | 低 | 中等 |
| 跨平台 | 否 | 是 | 是 |
| 用户体验 | 最佳 | 一般 | 良好 |
| 发布方式 | 应用商店 | Web部署 | 应用商店+热更新 |

```javascript
// 混合开发技术栈示例
const hybridStack = {
  前端: ['HTML5', 'CSS3', 'JavaScript', 'Vue/React'],
  容器: ['WebView', 'Cordova', 'Ionic'],
  原生: ['Android/Java', 'iOS/Swift'],
  通信: ['JSBridge', 'Plugin接口']
};
```

**知识链：** 移动开发演进 → 跨平台需求 → 混合开发方案 → 框架选型

### Q2: 混合开发的优缺点分析？

**答案：**

**优点：**
- **开发效率高**：一套代码多端运行，减少重复开发
- **维护成本低**：统一的业务逻辑和UI，便于维护
- **技能要求相对较低**：Web开发者可快速上手
- **热更新支持**：可绕过应用商店审核快速发布
- **快速迭代**：Web技术栈迭代快，新特性易集成

**缺点：**
- **性能相对较差**：受WebView性能限制
- **用户体验有差距**：无法达到原生的流畅度
- **调试复杂**：需要同时调试Web代码和原生代码
- **包体积相对较大**：包含Web运行时和原生代码
- **平台差异处理**：不同平台的WebView实现有差异

```javascript
// 性能优化策略
const optimizationStrategies = {
  启动优化: ['WebView预加载', '资源预缓存', 'UI骨架屏'],
  运行优化: ['虚拟列表', 'DOM复用', '事件代理'],
  内存优化: ['及时释放', '图片懒加载', '缓存清理']
};
```

**知识链：** 技术选型 → 成本效益分析 → 性能权衡 → 优化策略

---

## WebView技术核心

### Q3: Android WebView的工作原理是什么？如何优化WebView性能？

**答案：**
Android WebView是Android系统提供的能够显示Web内容的UI组件，基于Chromium内核实现。

**工作原理：**
```java
// WebView基础配置
WebView webView = findViewById(R.id.webview);
WebSettings settings = webView.getSettings();

// 启用JavaScript
settings.setJavaScriptEnabled(true);
// 设置User-Agent
settings.setUserAgentString("CustomApp/1.0");
// 缓存配置
settings.setCacheMode(WebSettings.LOAD_DEFAULT);

// 设置WebViewClient处理页面导航
webView.setWebViewClient(new WebViewClient() {
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, String url) {
        // 自定义URL处理逻辑
        return false;
    }
});
```

**性能优化策略：**

1. **启动优化**
```java
// WebView预加载
public class WebViewPool {
    private static Queue<WebView> webViewPool = new LinkedList<>();
    
    public static void preloadWebView(Context context) {
        WebView webView = new WebView(context);
        webView.loadUrl("about:blank");
        webViewPool.offer(webView);
    }
    
    public static WebView getWebView() {
        return webViewPool.poll();
    }
}
```

2. **内存优化**
```java
// 内存泄漏防护
@Override
protected void onDestroy() {
    if (webView != null) {
        webView.clearHistory();
        webView.clearCache(true);
        webView.loadUrl("about:blank");
        webView.removeAllViews();
        webView.destroy();
        webView = null;
    }
    super.onDestroy();
}
```

**知识链：** Android系统架构 → WebView组件 → Chromium内核 → 性能优化

### Q4: 如何实现JavaScript与Android原生代码的双向通信？

**答案：**
JavaScript与Android的通信主要通过JSBridge机制实现，有多种实现方式。

**1. addJavascriptInterface方式**
```java
// Android端暴露接口
public class JSInterface {
    private Context context;
    
    public JSInterface(Context context) {
        this.context = context;
    }
    
    @JavascriptInterface
    public void showToast(String message) {
        Toast.makeText(context, message, Toast.LENGTH_SHORT).show();
    }
    
    @JavascriptInterface
    public String getDeviceInfo() {
        return Build.MODEL + " " + Build.VERSION.RELEASE;
    }
}

// WebView中添加接口
webView.addJavascriptInterface(new JSInterface(this), "Android");
```

```javascript
// JavaScript端调用
Android.showToast("Hello from JS");
const deviceInfo = Android.getDeviceInfo();
```

**2. URL Scheme拦截方式**
```java
// Android端拦截URL
webView.setWebViewClient(new WebViewClient() {
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, String url) {
        if (url.startsWith("jsbridge://")) {
            handleJSBridgeCall(url);
            return true;
        }
        return false;
    }
});

private void handleJSBridgeCall(String url) {
    Uri uri = Uri.parse(url);
    String method = uri.getHost();
    String params = uri.getQueryParameter("params");
    
    // 处理不同的方法调用
    switch (method) {
        case "showToast":
            showToast(params);
            break;
    }
}
```

```javascript
// JavaScript端调用
function callNative(method, params, callback) {
    const callbackId = generateId();
    callbacks[callbackId] = callback;
    
    const url = `jsbridge://${method}?params=${encodeURIComponent(params)}&callbackId=${callbackId}`;
    window.location.href = url;
}
```

**3. 现代化JSBridge实现**
```javascript
// JavaScript端JSBridge封装
class JSBridge {
    constructor() {
        this.callbacks = {};
        this.callbackId = 0;
    }
    
    call(method, params = {}) {
        return new Promise((resolve, reject) => {
            const id = ++this.callbackId;
            this.callbacks[id] = { resolve, reject };
            
            const message = {
                method,
                params,
                callbackId: id
            };
            
            window.postMessage(JSON.stringify(message), '*');
        });
    }
    
    handleCallback(callbackId, error, result) {
        const callback = this.callbacks[callbackId];
        if (callback) {
            if (error) {
                callback.reject(new Error(error));
            } else {
                callback.resolve(result);
            }
            delete this.callbacks[callbackId];
        }
    }
}

// 使用示例
const bridge = new JSBridge();
bridge.call('getLocation').then(location => {
    console.log('Current location:', location);
});
```

**安全性考虑：**
```java
// 安全的JS接口实现
public class SecureJSInterface {
    @JavascriptInterface
    public void secureMethod(String data) {
        // 1. 参数验证
        if (TextUtils.isEmpty(data) || data.length() > MAX_LENGTH) {
            return;
        }
        
        // 2. 权限检查
        if (!hasPermission()) {
            return;
        }
        
        // 3. 数据清理
        data = sanitizeInput(data);
        
        // 4. 执行业务逻辑
        processData(data);
    }
}
```

**知识链：** JavaScript执行环境 → Android WebView → 进程间通信 → 安全防护

---

## 主流混合开发框架

### Q5: 对比Cordova、React Native、Flutter的优缺点？

**答案：**
三种框架代表了不同的跨平台开发思路。

**技术架构对比：**

| 框架 | 渲染方式 | 开发语言 | 性能 | 学习成本 |
|------|----------|----------|------|----------|
| Cordova | WebView | HTML/CSS/JS | 一般 | 低 |
| React Native | 原生组件 | JavaScript | 良好 | 中等 |
| Flutter | 自绘引擎 | Dart | 优秀 | 较高 |

**1. Cordova/PhoneGap**
```javascript
// Cordova插件使用示例
document.addEventListener('deviceready', function() {
    // 访问设备信息
    console.log(device.platform);
    
    // 调用相机
    navigator.camera.getPicture(onSuccess, onFail, {
        quality: 50,
        destinationType: Camera.DestinationType.FILE_URI
    });
}, false);

// 自定义插件开发
cordova.define("cordova/plugin/MyPlugin", function(require, exports, module) {
    var exec = require('cordova/exec');
    
    exports.customMethod = function(success, error, options) {
        exec(success, error, "MyPlugin", "customMethod", [options]);
    };
});
```

**优点：**
- 学习成本低，Web开发者易上手
- 插件生态丰富
- 一套代码多端运行
- 支持热更新

**缺点：**
- 性能受WebView限制
- 用户体验不如原生
- 调试复杂

**2. React Native**
```javascript
// React Native组件示例
import React, { useState, useEffect } from 'react';
import { View, Text, Button, StyleSheet } from 'react-native';

const LocationComponent = () => {
    const [location, setLocation] = useState(null);
    
    useEffect(() => {
        navigator.geolocation.getCurrentPosition(
            position => setLocation(position.coords),
            error => console.error(error)
        );
    }, []);
    
    return (
        <View style={styles.container}>
            <Text>纬度: {location?.latitude}</Text>
            <Text>经度: {location?.longitude}</Text>
        </View>
    );
};

const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center'
    }
});
```

**优点：**
- 接近原生的性能和体验
- React生态系统完善
- 热重载开发效率高
- Facebook大厂维护

**缺点：**
- 学习成本较高
- 版本升级可能有兼容性问题
- 某些复杂UI仍需原生开发

**3. Flutter**
```dart
// Flutter组件示例
class LocationWidget extends StatefulWidget {
  @override
  _LocationWidgetState createState() => _LocationWidgetState();
}

class _LocationWidgetState extends State<LocationWidget> {
  Position? _currentPosition;
  
  @override
  void initState() {
    super.initState();
    _getCurrentLocation();
  }
  
  _getCurrentLocation() async {
    try {
      Position position = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high
      );
      setState(() {
        _currentPosition = position;
      });
    } catch (e) {
      print(e);
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('纬度: ${_currentPosition?.latitude ?? '获取中...'}'),
        Text('经度: ${_currentPosition?.longitude ?? '获取中...'}'),
      ],
    );
  }
}
```

**优点：**
- 性能接近原生
- UI一致性好
- Google支持，发展前景好
- 自绘引擎，不受平台UI限制

**缺点：**
- Dart语言学习成本
- 生态系统相对较新
- 包体积较大

**知识链：** 跨平台需求 → 技术选型 → 架构设计 → 性能权衡

### Q6: Ionic框架的工作原理和最佳实践？

**答案：**
Ionic是基于Web技术构建移动应用的框架，现已演进到基于Capacitor的现代化方案。

**Ionic架构：**
```typescript
// Ionic + Angular 示例
import { Component } from '@angular/core';
import { Camera, CameraResultType } from '@capacitor/camera';

@Component({
  selector: 'app-home',
  template: `
    <ion-header>
      <ion-toolbar>
        <ion-title>相机示例</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content>
      <ion-button (click)="takePicture()">拍照</ion-button>
      <img *ngIf="photo" [src]="photo" />
    </ion-content>
  `
})
export class HomePage {
  photo: string | undefined;
  
  async takePicture() {
    try {
      const image = await Camera.getPhoto({
        quality: 90,
        allowEditing: true,
        resultType: CameraResultType.Uri
      });
      
      this.photo = image.webPath;
    } catch (error) {
      console.error('拍照失败', error);
    }
  }
}
```

**Capacitor vs Cordova：**
```json
// capacitor.config.ts
import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.app',
  appName: 'MyApp',
  webDir: 'dist',
  bundledWebRuntime: false,
  plugins: {
    Camera: {
      permissions: ['camera', 'storage']
    },
    Geolocation: {
      permissions: ['location']
    }
  }
};

export default config;
```

**性能优化实践：**
```typescript
// 虚拟滚动优化大列表
import { Component } from '@angular/core';

@Component({
  template: `
    <ion-content>
      <ion-virtual-scroll [items]="items" approxItemHeight="50px">
        <ion-item *virtualItem="let item">
          <ion-label>{{ item.name }}</ion-label>
        </ion-item>
      </ion-virtual-scroll>
    </ion-content>
  `
})
export class VirtualScrollExample {
  items = Array.from({length: 10000}, (_, i) => ({
    name: `Item ${i}`,
    id: i
  }));
}
```

**最佳实践：**

1. **性能优化**
```typescript
// 懒加载路由
const routes: Routes = [
  {
    path: 'home',
    loadChildren: () => import('./home/home.module').then(m => m.HomePageModule)
  }
];

// OnPush变更检测策略
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class OptimizedComponent {}
```

2. **原生功能集成**
```typescript
// 自定义Capacitor插件
import { registerPlugin } from '@capacitor/core';

export interface CustomPluginInterface {
  customMethod(options: { value: string }): Promise<{ result: string }>;
}

const CustomPlugin = registerPlugin<CustomPluginInterface>('CustomPlugin');

// 使用插件
async function useCustomPlugin() {
  const result = await CustomPlugin.customMethod({ value: 'test' });
  console.log(result.result);
}
```

**知识链：** Web技术栈 → Ionic框架 → Capacitor容器 → 原生API调用

---

## JavaScript与原生通信

### Q7: 设计一个高性能的JSBridge通信方案？

**答案：**
高性能JSBridge需要考虑通信效率、安全性、可靠性等多个方面。

**整体架构设计：**
```javascript
// JSBridge核心类
class JSBridge {
    constructor() {
        this.callbacks = new Map();
        this.callbackId = 0;
        this.messageQueue = [];
        this.isReady = false;
        
        this.init();
    }
    
    init() {
        // 监听原生消息
        window.addEventListener('message', this.handleNativeMessage.bind(this));
        // 检查原生环境是否就绪
        this.checkNativeReady();
    }
    
    // 调用原生方法
    async invoke(method, params = {}, options = {}) {
        return new Promise((resolve, reject) => {
            const callbackId = this.generateCallbackId();
            const timeout = options.timeout || 5000;
            
            // 设置超时处理
            const timeoutId = setTimeout(() => {
                this.callbacks.delete(callbackId);
                reject(new Error(`JSBridge调用超时: ${method}`));
            }, timeout);
            
            // 保存回调
            this.callbacks.set(callbackId, {
                resolve,
                reject,
                timeoutId,
                timestamp: Date.now()
            });
            
            const message = {
                type: 'invoke',
                method,
                params,
                callbackId
            };
            
            if (this.isReady) {
                this.sendToNative(message);
            } else {
                this.messageQueue.push(message);
            }
        });
    }
    
    // 批量发送消息优化
    sendToNative(message) {
        if (Array.isArray(message)) {
            // 批量发送
            window.postMessage({
                type: 'batch',
                messages: message
            });
        } else {
            window.postMessage(message);
        }
    }
    
    // 处理原生返回消息
    handleNativeMessage(event) {
        const { data } = event;
        
        if (data.type === 'callback') {
            this.handleCallback(data);
        } else if (data.type === 'event') {
            this.handleNativeEvent(data);
        }
    }
    
    handleCallback({ callbackId, error, result }) {
        const callback = this.callbacks.get(callbackId);
        if (!callback) return;
        
        clearTimeout(callback.timeoutId);
        this.callbacks.delete(callbackId);
        
        if (error) {
            callback.reject(new Error(error));
        } else {
            callback.resolve(result);
        }
    }
}
```

**Android端实现：**
```java
public class JSBridgeWebViewClient extends WebViewClient {
    private static final String BRIDGE_NAME = "JSBridge";
    private final Handler mainHandler = new Handler(Looper.getMainLooper());
    private final ExecutorService executor = Executors.newCachedThreadPool();
    
    @Override
    public boolean shouldOverrideUrlLoading(WebView view, String url) {
        if (url.startsWith("jsbridge://")) {
            handleJSBridgeCall(view, url);
            return true;
        }
        return super.shouldOverrideUrlLoading(view, url);
    }
    
    private void handleJSBridgeCall(WebView webView, String url) {
        executor.execute(() -> {
            try {
                Uri uri = Uri.parse(url);
                String method = uri.getHost();
                String paramsJson = uri.getQueryParameter("params");
                String callbackId = uri.getQueryParameter("callbackId");
                
                // 执行原生方法
                Object result = executeNativeMethod(method, paramsJson);
                
                // 返回结果
                mainHandler.post(() -> {
                    String js = String.format(
                        "window.JSBridge.handleCallback('%s', null, %s)",
                        callbackId,
                        gson.toJson(result)
                    );
                    webView.evaluateJavascript(js, null);
                });
                
            } catch (Exception e) {
                mainHandler.post(() -> {
                    String js = String.format(
                        "window.JSBridge.handleCallback('%s', '%s', null)",
                        callbackId,
                        e.getMessage()
                    );
                    webView.evaluateJavascript(js, null);
                });
            }
        });
    }
    
    // 执行原生方法
    private Object executeNativeMethod(String method, String paramsJson) {
        switch (method) {
            case "getDeviceInfo":
                return getDeviceInfo();
            case "showToast":
                JSONObject params = new JSONObject(paramsJson);
                showToast(params.getString("message"));
                return "success";
            case "getLocation":
                return getCurrentLocation();
            default:
                throw new IllegalArgumentException("未知方法: " + method);
        }
    }
}
```

**性能优化策略：**

1. **批量调用优化**
```javascript
// 批量调用管理器
class BatchCallManager {
    constructor(bridge) {
        this.bridge = bridge;
        this.batchQueue = [];
        this.batchTimer = null;
        this.batchSize = 10;
        this.batchTimeout = 16; // 一帧时间
    }
    
    addToBatch(method, params, resolve, reject) {
        this.batchQueue.push({ method, params, resolve, reject });
        
        if (this.batchQueue.length >= this.batchSize) {
            this.flushBatch();
        } else if (!this.batchTimer) {
            this.batchTimer = setTimeout(() => this.flushBatch(), this.batchTimeout);
        }
    }
    
    flushBatch() {
        if (this.batchQueue.length === 0) return;
        
        const batch = this.batchQueue.splice(0);
        clearTimeout(this.batchTimer);
        this.batchTimer = null;
        
        this.bridge.sendBatch(batch);
    }
}
```

2. **内存管理优化**
```javascript
// 内存管理
class MemoryManager {
    constructor(bridge) {
        this.bridge = bridge;
        this.cleanupInterval = setInterval(() => this.cleanup(), 30000);
    }
    
    cleanup() {
        const now = Date.now();
        const maxAge = 60000; // 1分钟超时
        
        for (const [id, callback] of this.bridge.callbacks) {
            if (now - callback.timestamp > maxAge) {
                clearTimeout(callback.timeoutId);
                this.bridge.callbacks.delete(id);
                callback.reject(new Error('回调超时被清理'));
            }
        }
    }
    
    destroy() {
        clearInterval(this.cleanupInterval);
    }
}
```

**安全性保障：**
```javascript
// 安全验证
class SecurityManager {
    constructor() {
        this.allowedMethods = new Set([
            'getDeviceInfo', 'getLocation', 'showToast'
        ]);
        this.rateLimiter = new Map();
    }
    
    validateCall(method, params) {
        // 方法白名单检查
        if (!this.allowedMethods.has(method)) {
            throw new Error(`不允许的方法: ${method}`);
        }
        
        // 频率限制
        if (this.isRateLimited(method)) {
            throw new Error(`方法调用过于频繁: ${method}`);
        }
        
        // 参数验证
        this.validateParams(method, params);
        
        return true;
    }
    
    isRateLimited(method) {
        const now = Date.now();
        const key = method;
        const limit = this.rateLimiter.get(key) || { count: 0, resetTime: now + 1000 };
        
        if (now > limit.resetTime) {
            limit.count = 0;
            limit.resetTime = now + 1000;
        }
        
        limit.count++;
        this.rateLimiter.set(key, limit);
        
        return limit.count > 10; // 每秒最多10次调用
    }
}
```

**知识链：** 进程间通信 → 消息队列 → 异步编程 → 性能优化 → 安全防护

---

## 原生功能调用

### Q8: 如何在混合开发中实现复杂的原生功能？比如相机、定位、推送？

**答案：**
复杂原生功能的实现需要考虑权限管理、异步处理、错误处理等多个方面。

**1. 相机功能实现**

**JavaScript端：**
```javascript
// 相机功能封装
class CameraManager {
    constructor(bridge) {
        this.bridge = bridge;
    }
    
    async takePicture(options = {}) {
        const defaultOptions = {
            quality: 80,
            maxWidth: 1920,
            maxHeight: 1920,
            source: 'camera', // camera, album, both
            format: 'jpeg' // jpeg, png
        };
        
        const finalOptions = { ...defaultOptions, ...options };
        
        try {
            // 检查权限
            const hasPermission = await this.bridge.invoke('checkCameraPermission');
            if (!hasPermission) {
                const granted = await this.bridge.invoke('requestCameraPermission');
                if (!granted) {
                    throw new Error('相机权限被拒绝');
                }
            }
            
            // 调用原生相机
            const result = await this.bridge.invoke('takePicture', finalOptions);
            return result;
            
        } catch (error) {
            console.error('拍照失败:', error);
            throw error;
        }
    }
    
    async pickFromGallery(options = {}) {
        try {
            const result = await this.bridge.invoke('pickFromGallery', options);
            return result;
        } catch (error) {
            console.error('选择图片失败:', error);
            throw error;
        }
    }
}

// 使用示例
const cameraManager = new CameraManager(bridge);

async function handleTakePhoto() {
    try {
        showLoading('正在启动相机...');
        
        const result = await cameraManager.takePicture({
            quality: 90,
            maxWidth: 1200
        });
        
        displayImage(result.imageUri);
        
    } catch (error) {
        showError('拍照失败: ' + error.message);
    } finally {
        hideLoading();
    }
}
```

**Android端实现：**
```java
// 相机管理类
public class CameraManager {
    private static final int REQUEST_CAMERA = 1001;
    private static final int REQUEST_GALLERY = 1002;
    private Activity activity;
    private JSBridge.Callback callback;
    
    public CameraManager(Activity activity) {
        this.activity = activity;
    }
    
    @JSBridgeMethod
    public void takePicture(JSONObject options, JSBridge.Callback callback) {
        this.callback = callback;
        
        try {
            // 检查权限
            if (!hasPermissions()) {
                requestPermissions();
                return;
            }
            
            // 启动相机
            Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
            if (intent.resolveActivity(activity.getPackageManager()) != null) {
                
                // 创建临时文件
                File photoFile = createImageFile();
                Uri photoURI = FileProvider.getUriForFile(activity,
                    "com.example.fileprovider", photoFile);
                
                intent.putExtra(MediaStore.EXTRA_OUTPUT, photoURI);
                activity.startActivityForResult(intent, REQUEST_CAMERA);
            } else {
                callback.error("设备不支持相机功能");
            }
            
        } catch (Exception e) {
            callback.error("启动相机失败: " + e.getMessage());
        }
    }
    
    public void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (callback == null) return;
        
        if (requestCode == REQUEST_CAMERA && resultCode == Activity.RESULT_OK) {
            try {
                // 处理拍摄的图片
                String imagePath = processImage(photoFile, options);
                
                JSONObject result = new JSONObject();
                result.put("success", true);
                result.put("imageUri", imagePath);
                result.put("imageSize", getFileSize(imagePath));
                
                callback.success(result);
                
            } catch (Exception e) {
                callback.error("处理图片失败: " + e.getMessage());
            }
        } else {
            callback.error("用户取消拍照");
        }
        
        callback = null;
    }
    
    private String processImage(File imageFile, JSONObject options) throws Exception {
        int quality = options.optInt("quality", 80);
        int maxWidth = options.optInt("maxWidth", 1920);
        int maxHeight = options.optInt("maxHeight", 1920);
        
        // 压缩图片
        Bitmap bitmap = BitmapFactory.decodeFile(imageFile.getAbsolutePath());
        bitmap = resizeBitmap(bitmap, maxWidth, maxHeight);
        
        // 保存压缩后的图片
        FileOutputStream out = new FileOutputStream(imageFile);
        bitmap.compress(Bitmap.CompressFormat.JPEG, quality, out);
        out.close();
        
        return imageFile.getAbsolutePath();
    }
}
```

**2. 定位功能实现**

**JavaScript端：**
```javascript
// 定位管理类
class LocationManager {
    constructor(bridge) {
        this.bridge = bridge;
        this.watchId = null;
    }
    
    async getCurrentLocation(options = {}) {
        const defaultOptions = {
            accuracy: 'high', // high, medium, low
            timeout: 10000,
            maxAge: 5 * 60 * 1000 // 5分钟缓存
        };
        
        const finalOptions = { ...defaultOptions, ...options };
        
        try {
            const result = await this.bridge.invoke('getCurrentLocation', finalOptions);
            return {
                latitude: result.latitude,
                longitude: result.longitude,
                accuracy: result.accuracy,
                timestamp: result.timestamp,
                address: result.address
            };
        } catch (error) {
            throw new Error(`获取位置失败: ${error.message}`);
        }
    }
    
    async startWatchPosition(callback, options = {}) {
        try {
            this.watchId = await this.bridge.invoke('startWatchPosition', options);
            
            // 监听位置更新事件
            this.bridge.on('locationUpdate', (data) => {
                if (data.watchId === this.watchId) {
                    callback(data.location);
                }
            });
            
            return this.watchId;
        } catch (error) {
            throw new Error(`开始位置监听失败: ${error.message}`);
        }
    }
    
    async stopWatchPosition() {
        if (this.watchId) {
            await this.bridge.invoke('stopWatchPosition', { watchId: this.watchId });
            this.bridge.off('locationUpdate');
            this.watchId = null;
        }
    }
}

// 使用示例
const locationManager = new LocationManager(bridge);

async function getCurrentPosition() {
    try {
        showLoading('正在获取位置...');
        
        const location = await locationManager.getCurrentLocation({
            accuracy: 'high',
            timeout: 15000
        });
        
        updateMapLocation(location);
        showLocationInfo(location);
        
    } catch (error) {
        showError('定位失败: ' + error.message);
    } finally {
        hideLoading();
    }
}
```

**Android端实现：**
```java
// 定位管理类
public class LocationManager {
    private FusedLocationProviderClient fusedLocationClient;
    private LocationCallback locationCallback;
    private Map<String, LocationCallback> watchCallbacks = new HashMap<>();
    
    public LocationManager(Context context) {
        fusedLocationClient = LocationServices.getFusedLocationProviderClient(context);
    }
    
    @JSBridgeMethod
    public void getCurrentLocation(JSONObject options, JSBridge.Callback callback) {
        try {
            if (!hasLocationPermission()) {
                callback.error("缺少位置权限");
                return;
            }
            
            LocationRequest locationRequest = createLocationRequest(options);
            
            fusedLocationClient.getCurrentLocation(
                locationRequest.getPriority(),
                null
            ).addOnSuccessListener(location -> {
                if (location != null) {
                    try {
                        JSONObject result = createLocationResult(location);
                        callback.success(result);
                    } catch (Exception e) {
                        callback.error("位置解析失败");
                    }
                } else {
                    callback.error("无法获取位置信息");
                }
            }).addOnFailureListener(e -> {
                callback.error("定位失败: " + e.getMessage());
            });
            
        } catch (Exception e) {
            callback.error("定位服务异常: " + e.getMessage());
        }
    }
    
    @JSBridgeMethod
    public void startWatchPosition(JSONObject options, JSBridge.Callback callback) {
        try {
            String watchId = UUID.randomUUID().toString();
            LocationRequest locationRequest = createLocationRequest(options);
            
            LocationCallback watchCallback = new LocationCallback() {
                @Override
                public void onLocationResult(LocationResult locationResult) {
                    if (locationResult == null) return;
                    
                    for (Location location : locationResult.getLocations()) {
                        try {
                            JSONObject event = new JSONObject();
                            event.put("type", "locationUpdate");
                            event.put("watchId", watchId);
                            event.put("location", createLocationResult(location));
                            
                            // 发送事件到JS
                            sendEventToJS(event);
                        } catch (Exception e) {
                            Log.e("LocationManager", "发送位置更新失败", e);
                        }
                    }
                }
            };
            
            fusedLocationClient.requestLocationUpdates(
                locationRequest,
                watchCallback,
                Looper.getMainLooper()
            );
            
            watchCallbacks.put(watchId, watchCallback);
            callback.success(watchId);
            
        } catch (Exception e) {
            callback.error("开始位置监听失败: " + e.getMessage());
        }
    }
    
    private JSONObject createLocationResult(Location location) throws JSONException {
        JSONObject result = new JSONObject();
        result.put("latitude", location.getLatitude());
        result.put("longitude", location.getLongitude());
        result.put("accuracy", location.getAccuracy());
        result.put("timestamp", location.getTime());
        
        // 逆地理编码获取地址
        String address = getAddressFromLocation(location);
        result.put("address", address);
        
        return result;
    }
}
```

**3. 推送功能实现**

**JavaScript端：**
```javascript
// 推送管理类
class PushManager {
    constructor(bridge) {
        this.bridge = bridge;
        this.init();
    }
    
    init() {
        // 监听推送消息
        this.bridge.on('pushMessage', this.handlePushMessage.bind(this));
        // 监听推送点击
        this.bridge.on('pushClick', this.handlePushClick.bind(this));
    }
    
    async registerPush(options = {}) {
        try {
            const result = await this.bridge.invoke('registerPush', options);
            return result.token;
        } catch (error) {
            throw new Error(`推送注册失败: ${error.message}`);
        }
    }
    
    async setAlias(alias) {
        try {
            await this.bridge.invoke('setPushAlias', { alias });
        } catch (error) {
            throw new Error(`设置别名失败: ${error.message}`);
        }
    }
    
    async setTags(tags) {
        try {
            await this.bridge.invoke('setPushTags', { tags });
        } catch (error) {
            throw new Error(`设置标签失败: ${error.message}`);
        }
    }
    
    handlePushMessage(message) {
        // 处理推送消息
        console.log('收到推送消息:', message);
        
        // 显示应用内通知
        this.showInAppNotification(message);
        
        // 触发自定义事件
        window.dispatchEvent(new CustomEvent('pushMessage', {
            detail: message
        }));
    }
    
    handlePushClick(payload) {
        // 处理推送点击
        console.log('推送被点击:', payload);
        
        // 根据推送内容进行页面跳转
        this.handlePushNavigation(payload);
    }
    
    showInAppNotification(message) {
        // 实现应用内通知UI
        const notification = document.createElement('div');
        notification.className = 'push-notification';
        notification.innerHTML = `
            <div class="push-title">${message.title}</div>
            <div class="push-body">${message.body}</div>
        `;
        document.body.appendChild(notification);
        
        // 3秒后自动消失
        setTimeout(() => {
            document.body.removeChild(notification);
        }, 3000);
    }
}

// 使用示例
const pushManager = new PushManager(bridge);

async function initPush() {
    try {
        const token = await pushManager.registerPush({
            sender: 'your-sender-id'
        });
        
        // 发送token到服务器
        await sendTokenToServer(token);
        
        // 设置用户别名和标签
        await pushManager.setAlias('user123');
        await pushManager.setTags(['vip', 'beijing']);
        
    } catch (error) {
        console.error('推送初始化失败:', error);
    }
}
```

**知识链：** 移动设备API → 权限系统 → 异步编程 → 事件驱动 → 用户体验

---

## 性能优化策略

### Q9: 如何优化混合应用的启动性能和运行性能？

**答案：**
混合应用性能优化需要从多个维度进行，包括启动优化、运行时优化、内存管理等。

**1. 启动性能优化**

**WebView预加载方案：**
```java
// WebView预加载池
public class WebViewPool {
    private static final int MAX_POOL_SIZE = 3;
    private static final Queue<WebView> availableWebViews = new ArrayDeque<>();
    private static final Set<WebView> allWebViews = new HashSet<>();
    
    public static void preloadWebView(Context context) {
        if (availableWebViews.size() >= MAX_POOL_SIZE) return;
        
        WebView webView = new WebView(context.getApplicationContext());
        initWebViewSettings(webView);
        
        // 预加载空白页面，初始化WebView内核
        webView.loadUrl("about:blank");
        
        synchronized (availableWebViews) {
            availableWebViews.offer(webView);
            allWebViews.add(webView);
        }
    }
    
    public static WebView acquire(Context context) {
        synchronized (availableWebViews) {
            WebView webView = availableWebViews.poll();
            if (webView == null) {
                webView = new WebView(context);
                initWebViewSettings(webView);
                allWebViews.add(webView);
            }
            return webView;
        }
    }
    
    public static void release(WebView webView) {
        if (webView != null && availableWebViews.size() < MAX_POOL_SIZE) {
            // 清理WebView状态
            webView.clearHistory();
            webView.clearCache(false);
            webView.loadUrl("about:blank");
            
            synchronized (availableWebViews) {
                availableWebViews.offer(webView);
            }
        }
    }
    
    private static void initWebViewSettings(WebView webView) {
        WebSettings settings = webView.getSettings();
        settings.setJavaScriptEnabled(true);
        settings.setDomStorageEnabled(true);
        settings.setDatabaseEnabled(true);
        settings.setCacheMode(WebSettings.LOAD_DEFAULT);
        
        // 硬件加速
        webView.setLayerType(View.LAYER_TYPE_HARDWARE, null);
    }
}
```

**资源预加载策略：**
```javascript
// 资源预加载管理器
class ResourcePreloader {
    constructor() {
        this.preloadedResources = new Map();
        this.preloadQueue = [];
        this.isPreloading = false;
    }
    
    // 预加载关键资源
    async preloadCriticalResources() {
        const criticalResources = [
            { type: 'script', url: '/js/vendor.js' },
            { type: 'script', url: '/js/app.js' },
            { type: 'style', url: '/css/app.css' },
            { type: 'image', url: '/images/logo.png' },
            { type: 'api', url: '/api/config' }
        ];
        
        // 并行预加载
        const promises = criticalResources.map(resource => 
            this.preloadResource(resource)
        );
        
        try {
            await Promise.allSettled(promises);
            console.log('关键资源预加载完成');
        } catch (error) {
            console.error('资源预加载失败:', error);
        }
    }
    
    async preloadResource(resource) {
        if (this.preloadedResources.has(resource.url)) {
            return this.preloadedResources.get(resource.url);
        }
        
        let promise;
        
        switch (resource.type) {
            case 'script':
                promise = this.preloadScript(resource.url);
                break;
            case 'style':
                promise = this.preloadStyle(resource.url);
                break;
            case 'image':
                promise = this.preloadImage(resource.url);
                break;
            case 'api':
                promise = this.preloadAPI(resource.url);
                break;
            default:
                promise = Promise.reject(new Error(`不支持的资源类型: ${resource.type}`));
        }
        
        this.preloadedResources.set(resource.url, promise);
        return promise;
    }
    
    preloadScript(url) {
        return new Promise((resolve, reject) => {
            const link = document.createElement('link');
            link.rel = 'preload';
            link.as = 'script';
            link.href = url;
            link.onload = () => resolve(url);
            link.onerror = () => reject(new Error(`Script preload failed: ${url}`));
            document.head.appendChild(link);
        });
    }
    
    preloadAPI(url) {
        return fetch(url, {
            method: 'GET',
            headers: { 'Content-Type': 'application/json' }
        }).then(response => {
            if (!response.ok) {
                throw new Error(`API preload failed: ${url}`);
            }
            return response.json();
        });
    }
}

// 启动优化管理器
class StartupOptimizer {
    constructor() {
        this.preloader = new ResourcePreloader();
        this.startTime = performance.now();
    }
    
    async optimizeStartup() {
        // 1. 显示启动画面
        this.showSplashScreen();
        
        // 2. 并行执行预加载任务
        const tasks = [
            this.preloader.preloadCriticalResources(),
            this.initializeCore(),
            this.warmupServices()
        ];
        
        try {
            await Promise.all(tasks);
            
            // 3. 确保最小启动时间（避免闪屏）
            const elapsedTime = performance.now() - this.startTime;
            const minStartupTime = 800;
            
            if (elapsedTime < minStartupTime) {
                await this.delay(minStartupTime - elapsedTime);
            }
            
            // 4. 隐藏启动画面，显示主界面
            this.hideSplashScreen();
            this.showMainInterface();
            
        } catch (error) {
            console.error('启动优化失败:', error);
            this.handleStartupError(error);
        }
    }
    
    showSplashScreen() {
        const splash = document.createElement('div');
        splash.id = 'splash-screen';
        splash.innerHTML = `
            <div class="splash-content">
                <img src="/images/logo.png" alt="Logo" class="logo">
                <div class="loading-indicator">
                    <div class="spinner"></div>
                    <div class="loading-text">加载中...</div>
                </div>
            </div>
        `;
        document.body.appendChild(splash);
    }
    
    async initializeCore() {
        // 初始化核心服务
        await Promise.all([
            this.initStorage(),
            this.initNetwork(),
            this.initAuth()
        ]);
    }
}
```

**2. 运行时性能优化**

**DOM操作优化：**
```javascript
// 高性能DOM操作管理器
class DOMOptimizer {
    constructor() {
        this.batchQueue = [];
        this.rafId = null;
    }
    
    // 批量DOM操作
    batchDOMOperations(operations) {
        this.batchQueue.push(...operations);
        
        if (!this.rafId) {
            this.rafId = requestAnimationFrame(() => {
                this.flushDOMOperations();
            });
        }
    }
    
    flushDOMOperations() {
        // 分离读取和写入操作
        const reads = this.batchQueue.filter(op => op.type === 'read');
        const writes = this.batchQueue.filter(op => op.type === 'write');
        
        // 先执行所有读操作
        const readResults = reads.map(op => op.execute());
        
        // 再执行所有写操作
        writes.forEach(op => op.execute());
        
        // 清空队列
        this.batchQueue = [];
        this.rafId = null;
        
        return readResults;
    }
    
    // 虚拟滚动实现
    createVirtualList(container, items, itemHeight, renderItem) {
        let scrollTop = 0;
        let containerHeight = container.clientHeight;
        
        const totalHeight = items.length * itemHeight;
        const visibleCount = Math.ceil(containerHeight / itemHeight) + 2;
        
        const viewport = document.createElement('div');
        viewport.style.height = totalHeight + 'px';
        viewport.style.position = 'relative';
        
        const content = document.createElement('div');
        content.style.position = 'absolute';
        content.style.top = '0px';
        content.style.width = '100%';
        
        viewport.appendChild(content);
        container.appendChild(viewport);
        
        const updateVisibleItems = () => {
            const startIndex = Math.floor(scrollTop / itemHeight);
            const endIndex = Math.min(startIndex + visibleCount, items.length);
            
            // 清空当前内容
            content.innerHTML = '';
            
            // 渲染可见项目
            for (let i = startIndex; i < endIndex; i++) {
                const item = renderItem(items[i], i);
                item.style.position = 'absolute';
                item.style.top = (i * itemHeight) + 'px';
                item.style.height = itemHeight + 'px';
                content.appendChild(item);
            }
        };
        
        // 监听滚动事件
        container.addEventListener('scroll', (e) => {
            scrollTop = e.target.scrollTop;
            updateVisibleItems();
        });
        
        // 初始渲染
        updateVisibleItems();
        
        return {
            updateItems: (newItems) => {
                items = newItems;
                viewport.style.height = items.length * itemHeight + 'px';
                updateVisibleItems();
            }
        };
    }
}
```

**内存管理优化：**
```javascript
// 内存管理器
class MemoryManager {
    constructor() {
        this.observers = new Set();
        this.imageCache = new Map();
        this.componentCache = new Map();
        this.maxCacheSize = 50;
        
        this.setupMemoryMonitoring();
    }
    
    setupMemoryMonitoring() {
        // 监听内存警告
        if ('memory' in performance) {
            setInterval(() => {
                const memInfo = performance.memory;
                const usedRatio = memInfo.usedJSHeapSize / memInfo.jsHeapSizeLimit;
                
                if (usedRatio > 0.8) {
                    console.warn('内存使用率过高:', usedRatio);
                    this.triggerGarbageCollection();
                }
            }, 10000);
        }
        
        // 监听页面可见性变化
        document.addEventListener('visibilitychange', () => {
            if (document.hidden) {
                this.cleanupInactiveResources();
            }
        });
    }
    
    // 智能图片缓存
    cacheImage(url, element) {
        if (this.imageCache.has(url)) {
            return this.imageCache.get(url);
        }
        
        const img = new Image();
        const promise = new Promise((resolve, reject) => {
            img.onload = () => resolve(img);
            img.onerror = reject;
        });
        
        img.src = url;
        
        // LRU缓存策略
        if (this.imageCache.size >= this.maxCacheSize) {
            const firstKey = this.imageCache.keys().next().value;
            this.imageCache.delete(firstKey);
        }
        
        this.imageCache.set(url, promise);
        return promise;
    }
    
    // 组件实例缓存
    cacheComponent(type, props, instance) {
        const key = this.generateCacheKey(type, props);
        this.componentCache.set(key, {
            instance,
            lastUsed: Date.now()
        });
    }
    
    getFromCache(type, props) {
        const key = this.generateCacheKey(type, props);
        const cached = this.componentCache.get(key);
        
        if (cached) {
            cached.lastUsed = Date.now();
            return cached.instance;
        }
        
        return null;
    }
    
    triggerGarbageCollection() {
        // 清理过期缓存
        this.cleanExpiredCache();
        
        // 清理未使用的DOM节点
        this.cleanupDOMNodes();
        
        // 触发强制垃圾回收（如果支持）
        if (window.gc) {
            window.gc();
        }
    }
    
    cleanExpiredCache() {
        const now = Date.now();
        const maxAge = 5 * 60 * 1000; // 5分钟
        
        for (const [key, cached] of this.componentCache) {
            if (now - cached.lastUsed > maxAge) {
                this.componentCache.delete(key);
            }
        }
    }
}
```

**网络请求优化：**
```javascript
// 网络请求优化器
class NetworkOptimizer {
    constructor() {
        this.requestCache = new Map();
        this.pendingRequests = new Map();
        this.retryQueue = [];
    }
    
    // 请求去重
    async request(url, options = {}) {
        const key = this.generateRequestKey(url, options);
        
        // 检查是否有相同的请求正在进行
        if (this.pendingRequests.has(key)) {
            return this.pendingRequests.get(key);
        }
        
        // 检查缓存
        if (options.cache !== 'no-cache' && this.requestCache.has(key)) {
            const cached = this.requestCache.get(key);
            if (this.isCacheValid(cached)) {
                return cached.data;
            }
        }
        
        // 发起新请求
        const requestPromise = this.makeRequest(url, options);
        this.pendingRequests.set(key, requestPromise);
        
        try {
            const response = await requestPromise;
            
            // 缓存响应
            if (options.cache !== 'no-store') {
                this.requestCache.set(key, {
                    data: response,
                    timestamp: Date.now(),
                    ttl: options.cacheTTL || 5 * 60 * 1000
                });
            }
            
            return response;
        } finally {
            this.pendingRequests.delete(key);
        }
    }
    
    // 请求重试机制
    async makeRequest(url, options) {
        const maxRetries = options.maxRetries || 3;
        let lastError;
        
        for (let i = 0; i <= maxRetries; i++) {
            try {
                const response = await fetch(url, options);
                
                if (!response.ok) {
                    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
                }
                
                return await response.json();
            } catch (error) {
                lastError = error;
                
                if (i < maxRetries) {
                    // 指数退避重试
                    const delay = Math.min(1000 * Math.pow(2, i), 10000);
                    await this.delay(delay);
                }
            }
        }
        
        throw lastError;
    }
    
    // 请求批处理
    batchRequests(requests) {
        return Promise.all(
            requests.map(req => this.request(req.url, req.options))
        );
    }
}
```

**知识链：** 应用生命周期 → 资源加载 → 渲染优化 → 内存管理 → 网络优化

---

## 安全防护

### Q10: 混合应用面临哪些安全威胁？如何防护？

**答案：**
混合应用面临多种安全威胁，需要从多个层面进行防护。

**1. 主要安全威胁**

**威胁分类：**
- **代码注入攻击**：JavaScript注入、SQL注入
- **数据泄露**：敏感数据存储不当、传输未加密
- **中间人攻击**：网络传输被劫持
- **逆向工程**：应用被反编译、源码泄露
- **恶意应用**：山寨应用、恶意重打包

**2. WebView安全防护**

```java
// 安全的WebView配置
public class SecureWebViewManager {
    
    public static void setupSecureWebView(WebView webView) {
        WebSettings settings = webView.getSettings();
        
        // 基础安全设置
        settings.setJavaScriptEnabled(true);
        settings.setAllowFileAccess(false); // 禁止文件访问
        settings.setAllowFileAccessFromFileURLs(false);
        settings.setAllowUniversalAccessFromFileURLs(false);
        settings.setAllowContentAccess(false);
        
        // 禁用不必要的功能
        settings.setGeolocationEnabled(false);
        settings.setDatabaseEnabled(false);
        
        // 设置安全的User-Agent
        String userAgent = settings.getUserAgentString();
        settings.setUserAgentString(userAgent + " SecureApp/1.0");
        
        // 禁用调试
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT) {
            WebView.setWebContentsDebuggingEnabled(false);
        }
        
        // 设置安全的WebViewClient
        webView.setWebViewClient(new SecureWebViewClient());
        webView.setWebChromeClient(new SecureWebChromeClient());
    }
    
    private static class SecureWebViewClient extends WebViewClient {
        private final Set<String> allowedDomains = new HashSet<>();
        
        public SecureWebViewClient() {
            // 配置允许的域名白名单
            allowedDomains.add("yourdomain.com");
            allowedDomains.add("api.yourdomain.com");
        }
        
        @Override
        public boolean shouldOverrideUrlLoading(WebView view, WebResourceRequest request) {
            Uri uri = request.getUrl();
            String host = uri.getHost();
            
            // 域名白名单检查
            if (!isAllowedDomain(host)) {
                Log.w("Security", "Blocked unauthorized domain: " + host);
                return true; // 拦截请求
            }
            
            // HTTPS检查
            if (!"https".equals(uri.getScheme())) {
                Log.w("Security", "Blocked non-HTTPS request: " + uri);
                return true;
            }
            
            return super.shouldOverrideUrlLoading(view, request);
        }
        
        @Override
        public WebResourceResponse shouldInterceptRequest(WebView view, WebResourceRequest request) {
            Uri uri = request.getUrl();
            
            // 拦截恶意请求
            if (isBlacklistedUrl(uri.toString())) {
                return new WebResourceResponse("text/plain", "UTF-8", 
                    new ByteArrayInputStream("Blocked".getBytes()));
            }
            
            return super.shouldInterceptRequest(view, request);
        }
        
        private boolean isAllowedDomain(String host) {
            if (host == null) return false;
            
            for (String domain : allowedDomains) {
                if (host.equals(domain) || host.endsWith("." + domain)) {
                    return true;
                }
            }
            return false;
        }
        
        private boolean isBlacklistedUrl(String url) {
            // 检查黑名单URL模式
            String[] blacklistPatterns = {
                "javascript:",
                "data:",
                "file:",
                "ftp:"
            };
            
            for (String pattern : blacklistPatterns) {
                if (url.startsWith(pattern)) {
                    return true;
                }
            }
            return false;
        }
    }
}
```

**3. JavaScript安全防护**

```javascript
// 安全的JSBridge实现
class SecureJSBridge {
    constructor() {
        this.allowedMethods = new Set([
            'getDeviceInfo', 'showToast', 'getLocation', 
            'takePicture', 'makePhoneCall'
        ]);
        
        this.rateLimiter = new Map();
        this.sessionToken = this.generateSessionToken();
        this.csrfToken = this.generateCSRFToken();
    }
    
    async invoke(method, params = {}) {
        // 1. 方法白名单验证
        if (!this.allowedMethods.has(method)) {
            throw new Error(`Unauthorized method: ${method}`);
        }
        
        // 2. 频率限制
        if (this.isRateLimited(method)) {
            throw new Error(`Rate limit exceeded for method: ${method}`);
        }
        
        // 3. 参数验证和清理
        const sanitizedParams = this.sanitizeParams(method, params);
        
        // 4. 添加安全头
        const secureParams = {
            ...sanitizedParams,
            sessionToken: this.sessionToken,
            csrfToken: this.csrfToken,
            timestamp: Date.now()
        };
        
        // 5. 签名验证
        const signature = await this.signRequest(method, secureParams);
        secureParams.signature = signature;
        
        return this.sendToNative(method, secureParams);
    }
    
    sanitizeParams(method, params) {
        const sanitized = {};
        
        // 根据方法类型进行参数验证
        switch (method) {
            case 'showToast':
                sanitized.message = this.sanitizeString(params.message, 100);
                break;
            case 'getLocation':
                sanitized.accuracy = params.accuracy === 'high' ? 'high' : 'medium';
                sanitized.timeout = Math.min(params.timeout || 10000, 30000);
                break;
            case 'takePicture':
                sanitized.quality = Math.max(10, Math.min(params.quality || 80, 100));
                sanitized.maxWidth = Math.min(params.maxWidth || 1920, 4096);
                break;
        }
        
        return sanitized;
    }
    
    sanitizeString(str, maxLength) {
        if (typeof str !== 'string') return '';
        
        // 去除HTML标签和脚本
        str = str.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
        str = str.replace(/<[^>]*>/g, '');
        
        // 转义特殊字符
        str = str
            .replace(/&/g, '&amp;')
            .replace(/</g, '&lt;')
            .replace(/>/g, '&gt;')
            .replace(/"/g, '&quot;')
            .replace(/'/g, '&#x27;');
        
        // 限制长度
        return str.substring(0, maxLength);
    }
    
    async signRequest(method, params) {
        // 生成请求签名
        const message = method + JSON.stringify(params) + this.sessionToken;
        const encoder = new TextEncoder();
        const data = encoder.encode(message);
        
        const keyMaterial = await crypto.subtle.importKey(
            'raw',
            encoder.encode(this.getSecretKey()),
            { name: 'HMAC', hash: 'SHA-256' },
            false,
            ['sign']
        );
        
        const signature = await crypto.subtle.sign('HMAC', keyMaterial, data);
        return Array.from(new Uint8Array(signature))
            .map(b => b.toString(16).padStart(2, '0'))
            .join('');
    }
    
    isRateLimited(method) {
        const now = Date.now();
        const key = method;
        const limit = this.rateLimiter.get(key) || { count: 0, resetTime: now + 1000 };
        
        if (now > limit.resetTime) {
            limit.count = 0;
            limit.resetTime = now + 1000;
        }
        
        limit.count++;
        this.rateLimiter.set(key, limit);
        
        // 不同方法的限制次数
        const methodLimits = {
            'getDeviceInfo': 5,
            'showToast': 10,
            'getLocation': 5,
            'takePicture': 3,
            'makePhoneCall': 2
        };
        
        return limit.count > (methodLimits[method] || 5);
    }
}
```

**4. 数据安全防护**

```javascript
// 安全存储管理器
class SecureStorage {
    constructor() {
        this.storageKey = this.generateStorageKey();
        this.encryptionKey = null;
        this.init();
    }
    
    async init() {
        // 生成或获取加密密钥
        this.encryptionKey = await this.getOrCreateEncryptionKey();
    }
    
    async setItem(key, value, options = {}) {
        try {
            const data = {
                value,
                timestamp: Date.now(),
                expiry: options.expiry || null,
                encrypted: options.encrypt || false
            };
            
            let serialized = JSON.stringify(data);
            
            // 敏感数据加密
            if (options.encrypt) {
                serialized = await this.encrypt(serialized);
            }
            
            const storageData = {
                data: serialized,
                hash: await this.computeHash(serialized)
            };
            
            localStorage.setItem(this.getStorageKey(key), JSON.stringify(storageData));
        } catch (error) {
            console.error('SecureStorage.setItem failed:', error);
            throw error;
        }
    }
    
    async getItem(key, options = {}) {
        try {
            const stored = localStorage.getItem(this.getStorageKey(key));
            if (!stored) return null;
            
            const storageData = JSON.parse(stored);
            
            // 完整性验证
            const computedHash = await this.computeHash(storageData.data);
            if (computedHash !== storageData.hash) {
                console.warn('数据完整性验证失败');
                this.removeItem(key);
                return null;
            }
            
            let serialized = storageData.data;
            
            // 解密数据
            if (storageData.data.startsWith('encrypted:')) {
                serialized = await this.decrypt(storageData.data);
            }
            
            const data = JSON.parse(serialized);
            
            // 检查过期时间
            if (data.expiry && Date.now() > data.expiry) {
                this.removeItem(key);
                return null;
            }
            
            return data.value;
        } catch (error) {
            console.error('SecureStorage.getItem failed:', error);
            return null;
        }
    }
    
    async encrypt(data) {
        const encoder = new TextEncoder();
        const dataBuffer = encoder.encode(data);
        
        const iv = crypto.getRandomValues(new Uint8Array(12));
        const encrypted = await crypto.subtle.encrypt(
            { name: 'AES-GCM', iv },
            this.encryptionKey,
            dataBuffer
        );
        
        const encryptedArray = new Uint8Array(encrypted);
        const combined = new Uint8Array(iv.length + encryptedArray.length);
        combined.set(iv);
        combined.set(encryptedArray, iv.length);
        
        return 'encrypted:' + Array.from(combined)
            .map(b => b.toString(16).padStart(2, '0'))
            .join('');
    }
    
    async decrypt(encryptedData) {
        const data = encryptedData.replace('encrypted:', '');
        const combined = new Uint8Array(
            data.match(/.{2}/g).map(byte => parseInt(byte, 16))
        );
        
        const iv = combined.slice(0, 12);
        const encrypted = combined.slice(12);
        
        const decrypted = await crypto.subtle.decrypt(
            { name: 'AES-GCM', iv },
            this.encryptionKey,
            encrypted
        );
        
        const decoder = new TextDecoder();
        return decoder.decode(decrypted);
    }
    
    async getOrCreateEncryptionKey() {
        const keyData = localStorage.getItem('__encryption_key__');
        
        if (keyData) {
            const keyBuffer = new Uint8Array(
                keyData.match(/.{2}/g).map(byte => parseInt(byte, 16))
            );
            
            return await crypto.subtle.importKey(
                'raw',
                keyBuffer,
                { name: 'AES-GCM' },
                false,
                ['encrypt', 'decrypt']
            );
        }
        
        // 生成新密钥
        const key = await crypto.subtle.generateKey(
            { name: 'AES-GCM', length: 256 },
            true,
            ['encrypt', 'decrypt']
        );
        
        const exported = await crypto.subtle.exportKey('raw', key);
        const keyString = Array.from(new Uint8Array(exported))
            .map(b => b.toString(16).padStart(2, '0'))
            .join('');
        
        localStorage.setItem('__encryption_key__', keyString);
        return key;
    }
}
```

**5. 网络安全防护**

```javascript
// 安全HTTP客户端
class SecureHttpClient {
    constructor(baseURL, options = {}) {
        this.baseURL = baseURL;
        this.apiKey = options.apiKey;
        this.timeout = options.timeout || 10000;
        this.retryCount = options.retryCount || 3;
        
        // 证书锁定（Certificate Pinning）
        this.pinnedCertificates = options.pinnedCertificates || [];
    }
    
    async request(url, options = {}) {
        const fullURL = this.resolveURL(url);
        
        // URL验证
        if (!this.isValidURL(fullURL)) {
            throw new Error('Invalid URL');
        }
        
        const requestOptions = {
            ...options,
            headers: {
                ...this.getSecurityHeaders(),
                ...options.headers
            },
            credentials: 'omit', // 不发送cookies
            timeout: this.timeout
        };
        
        // 添加请求签名
        if (options.body) {
            requestOptions.headers['X-Request-Signature'] = 
                await this.signRequest(options.body);
        }
        
        let lastError;
        
        for (let i = 0; i < this.retryCount; i++) {
            try {
                const response = await this.fetchWithTimeout(fullURL, requestOptions);
                
                // 响应验证
                await this.validateResponse(response);
                
                return response.json();
            } catch (error) {
                lastError = error;
                
                if (i < this.retryCount - 1) {
                    await this.delay(Math.pow(2, i) * 1000);
                }
            }
        }
        
        throw lastError;
    }
    
    getSecurityHeaders() {
        return {
            'Content-Type': 'application/json',
            'X-Requested-With': 'XMLHttpRequest',
            'X-API-Key': this.apiKey,
            'X-Client-Version': '1.0.0',
            'X-Request-ID': this.generateRequestId()
        };
    }
    
    async validateResponse(response) {
        // 状态码检查
        if (!response.ok) {
            throw new Error(`HTTP ${response.status}: ${response.statusText}`);
        }
        
        // 内容类型检查
        const contentType = response.headers.get('content-type');
        if (!contentType || !contentType.includes('application/json')) {
            throw new Error('Invalid content type');
        }
        
        // 响应大小检查
        const contentLength = response.headers.get('content-length');
        if (contentLength && parseInt(contentLength) > 10 * 1024 * 1024) { // 10MB
            throw new Error('Response too large');
        }
        
        return true;
    }
    
    isValidURL(url) {
        try {
            const parsed = new URL(url);
            
            // 协议检查
            if (parsed.protocol !== 'https:') {
                return false;
            }
            
            // 域名白名单检查
            const allowedHosts = ['api.yourdomain.com', 'cdn.yourdomain.com'];
            if (!allowedHosts.includes(parsed.hostname)) {
                return false;
            }
            
            return true;
        } catch {
            return false;
        }
    }
}
```

**知识链：** 信息安全基础 → Web安全 → 移动应用安全 → 加密技术 → 防护策略

---

## 综合应用题

### Q11: 设计一个完整的混合开发项目架构，包括技术选型、目录结构、构建流程等？

**答案：**
这是一个综合性的架构设计问题，需要考虑多个方面。

**1. 技术选型决策**

```javascript
// 技术栈选型分析
const techStackAnalysis = {
  前端框架: {
    选择: 'Vue 3 + TypeScript',
    理由: [
      '学习成本低，团队熟悉度高',
      'TypeScript提供类型安全',
      'Composition API适合复杂业务逻辑',
      '生态成熟，插件丰富'
    ]
  },
  
  混合容器: {
    选择: 'Capacitor',
    理由: [
      '现代化架构，基于Web标准',
      '插件生态完善',
      '支持PWA',
      'Ionic团队维护，稳定性好'
    ]
  },
  
  状态管理: {
    选择: 'Pinia',
    理由: [
      'Vue 3官方推荐',
      '更好的TypeScript支持',
      '模块化设计',
      '开发工具支持'
    ]
  },
  
  UI框架: {
    选择: 'Ionic + 自定义组件',
    理由: [
      '移动端优化',
      '原生体验',
      '主题定制灵活',
      '组件丰富'
    ]
  }
};
```

**2. 项目目录结构**

```
hybrid-app/
├── android/                 # Android原生项目
│   ├── app/
│   │   ├── src/main/java/
│   │   └── capacitor.build.gradle
│   └── capacitor.settings.gradle
├── ios/                     # iOS原生项目
│   ├── App/
│   └── Podfile
├── src/                     # 前端源码
│   ├── components/          # 通用组件
│   │   ├── base/           # 基础组件
│   │   ├── business/       # 业务组件
│   │   └── layout/         # 布局组件
│   ├── views/              # 页面组件
│   │   ├── home/
│   │   ├── user/
│   │   └── settings/
│   ├── services/           # 服务层
│   │   ├── api/           # API服务
│   │   ├── storage/       # 存储服务
│   │   ├── native/        # 原生功能封装
│   │   └── utils/         # 工具函数
│   ├── stores/            # 状态管理
│   │   ├── user.ts
│   │   ├── app.ts
│   │   └── index.ts
│   ├── router/            # 路由配置
│   ├── types/             # TypeScript类型定义
│   ├── assets/            # 静态资源
│   │   ├── images/
│   │   ├── icons/
│   │   └── styles/
│   ├── plugins/           # 插件配置
│   └── main.ts           # 入口文件
├── public/                # 公共资源
├── tests/                 # 测试文件
│   ├── unit/
│   ├── e2e/
│   └── __mocks__/
├── scripts/               # 构建脚本
├── docs/                  # 项目文档
├── capacitor.config.ts    # Capacitor配置
├── vite.config.ts        # Vite配置
├── tsconfig.json         # TypeScript配置
└── package.json          # 项目配置
```

**3. 核心架构实现**

**服务层架构：**
```typescript
// services/base/BaseService.ts
export abstract class BaseService {
  protected apiClient: ApiClient;
  protected storage: StorageService;
  
  constructor() {
    this.apiClient = new ApiClient();
    this.storage = new StorageService();
  }
  
  protected async handleRequest<T>(
    request: () => Promise<T>,
    options: {
      cache?: boolean;
      cacheKey?: string;
      cacheTTL?: number;
    } = {}
  ): Promise<T> {
    try {
      // 缓存检查
      if (options.cache && options.cacheKey) {
        const cached = await this.storage.get(options.cacheKey);
        if (cached) return cached;
      }
      
      const result = await request();
      
      // 缓存结果
      if (options.cache && options.cacheKey) {
        await this.storage.set(
          options.cacheKey, 
          result, 
          options.cacheTTL
        );
      }
      
      return result;
    } catch (error) {
      this.handleError(error);
      throw error;
    }
  }
  
  protected handleError(error: any): void {
    console.error(`[${this.constructor.name}] Error:`, error);
    // 错误上报
    ErrorReporter.report(error);
  }
}

// services/api/UserService.ts
export class UserService extends BaseService {
  async getProfile(): Promise<UserProfile> {
    return this.handleRequest(
      () => this.apiClient.get('/user/profile'),
      {
        cache: true,
        cacheKey: 'user_profile',
        cacheTTL: 5 * 60 * 1000 // 5分钟
      }
    );
  }
  
  async updateProfile(profile: Partial<UserProfile>): Promise<void> {
    await this.handleRequest(
      () => this.apiClient.put('/user/profile', profile)
    );
    
    // 清除缓存
    await this.storage.remove('user_profile');
  }
}
```

**原生功能封装：**
```typescript
// services/native/NativeService.ts
import { Capacitor } from '@capacitor/core';
import { Camera, CameraResultType } from '@capacitor/camera';
import { Geolocation } from '@capacitor/geolocation';

export class NativeService {
  static isNative(): boolean {
    return Capacitor.isNativePlatform();
  }
  
  static async takePicture(options: CameraOptions = {}): Promise<string> {
    if (!this.isNative()) {
      throw new Error('Camera not available in web environment');
    }
    
    try {
      const image = await Camera.getPhoto({
        quality: options.quality || 90,
        allowEditing: options.allowEditing || false,
        resultType: CameraResultType.Uri,
        ...options
      });
      
      return image.webPath!;
    } catch (error) {
      console.error('Camera error:', error);
      throw new Error('Failed to take picture');
    }
  }
  
  static async getCurrentLocation(): Promise<LocationData> {
    try {
      const coordinates = await Geolocation.getCurrentPosition({
        enableHighAccuracy: true,
        timeout: 10000
      });
      
      return {
        latitude: coordinates.coords.latitude,
        longitude: coordinates.coords.longitude,
        accuracy: coordinates.coords.accuracy,
        timestamp: coordinates.timestamp
      };
    } catch (error) {
      console.error('Geolocation error:', error);
      throw new Error('Failed to get location');
    }
  }
}
```

**状态管理架构：**
```typescript
// stores/user.ts
import { defineStore } from 'pinia';
import { UserService } from '@/services/api/UserService';

export const useUserStore = defineStore('user', {
  state: () => ({
    profile: null as UserProfile | null,
    isAuthenticated: false,
    loading: false
  }),
  
  getters: {
    displayName(): string {
      return this.profile?.nickname || this.profile?.username || '用户';
    },
    
    hasPermission() {
      return (permission: string): boolean => {
        return this.profile?.permissions?.includes(permission) || false;
      };
    }
  },
  
  actions: {
    async fetchProfile() {
      this.loading = true;
      try {
        const userService = new UserService();
        this.profile = await userService.getProfile();
        this.isAuthenticated = true;
      } catch (error) {
        this.profile = null;
        this.isAuthenticated = false;
        throw error;
      } finally {
        this.loading = false;
      }
    },
    
    async updateProfile(updates: Partial<UserProfile>) {
      const userService = new UserService();
      await userService.updateProfile(updates);
      
      // 更新本地状态
      if (this.profile) {
        Object.assign(this.profile, updates);
      }
    },
    
    logout() {
      this.profile = null;
      this.isAuthenticated = false;
    }
  }
});
```

**4. 构建流程设计**

**Vite配置：**
```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { resolve } from 'path';

export default defineConfig({
  plugins: [vue()],
  
  resolve: {
    alias: {
      '@': resolve(__dirname, 'src')
    }
  },
  
  build: {
    target: 'es2015',
    outDir: 'dist',
    assetsDir: 'assets',
    
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['vue', 'vue-router', 'pinia'],
          ionic: ['@ionic/vue'],
          capacitor: ['@capacitor/core', '@capacitor/camera', '@capacitor/geolocation']
        }
      }
    }
  },
  
  server: {
    port: 8080,
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  }
});
```

**Capacitor配置：**
```typescript
// capacitor.config.ts
import { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.hybridapp',
  appName: 'Hybrid App',
  webDir: 'dist',
  bundledWebRuntime: false,
  
  server: {
    androidScheme: 'https'
  },
  
  plugins: {
    Camera: {
      permissions: ['camera', 'photos']
    },
    
    Geolocation: {
      permissions: ['location']
    },
    
    PushNotifications: {
      presentationOptions: ['badge', 'sound', 'alert']
    }
  },
  
  android: {
    allowMixedContent: false,
    captureInput: true,
    webContentsDebuggingEnabled: false
  },
  
  ios: {
    scheme: 'App'
  }
};

export default config;
```

**构建脚本：**
```json
// package.json scripts
{
  "scripts": {
    "dev": "vite",
    "build": "vue-tsc --noEmit && vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:e2e": "cypress open",
    "lint": "eslint . --ext .vue,.js,.jsx,.cjs,.mjs,.ts,.tsx,.cts,.mts",
    "lint:fix": "eslint . --ext .vue,.js,.jsx,.cjs,.mjs,.ts,.tsx,.cts,.mts --fix",
    
    "cap:add": "npx cap add",
    "cap:sync": "npx cap sync",
    "cap:open": "npx cap open",
    "cap:run": "npx cap run",
    
    "build:web": "npm run build",
    "build:android": "npm run build && npx cap copy android && npx cap run android",
    "build:ios": "npm run build && npx cap copy ios && npx cap run ios",
    
    "release:android": "npm run build && npx cap copy android && cd android && ./gradlew assembleRelease",
    "release:ios": "npm run build && npx cap copy ios"
  }
}
```

**5. 开发工作流**

```bash
# 开发流程脚本
#!/bin/bash

# 1. 开发环境启动
dev_start() {
  echo "启动开发环境..."
  npm run dev &
  
  # 等待服务启动
  sleep 3
  
  # 同步到原生项目
  npx cap sync
  
  echo "开发环境已启动"
}

# 2. 代码质量检查
quality_check() {
  echo "执行代码质量检查..."
  
  # 类型检查
  npm run type-check
  
  # 代码规范检查
  npm run lint
  
  # 单元测试
  npm run test
  
  echo "代码质量检查完成"
}

# 3. 构建发布
build_release() {
  platform=$1
  
  echo "构建${platform}发布包..."
  
  # 构建Web资源
  npm run build
  
  # 同步到原生项目
  npx cap copy $platform
  
  case $platform in
    "android")
      cd android
      ./gradlew assembleRelease
      ;;
    "ios")
      npx cap open ios
      echo "请在Xcode中构建发布包"
      ;;
  esac
  
  echo "${platform}发布包构建完成"
}
```

**知识链：** 架构设计 → 技术选型 → 项目组织 → 构建工具 → 开发流程

### Q12: 如何处理混合应用的版本更新和热更新？

**答案：**
版本更新是混合应用的重要能力，需要考虑不同类型的更新策略。

**更新类型分类：**
- **应用商店更新**：原生代码、重大功能更新
- **热更新**：Web资源、业务逻辑更新
- **配置更新**：远程配置、特性开关

**热更新实现方案：**

```javascript
// 热更新管理器
class HotUpdateManager {
    constructor(options = {}) {
        this.updateServerUrl = options.updateServerUrl;
        this.currentVersion = options.currentVersion || '1.0.0';
        this.checkInterval = options.checkInterval || 30 * 60 * 1000; // 30分钟
        this.forceUpdateThreshold = options.forceUpdateThreshold || 3; // 3个版本差
        
        this.init();
    }
    
    async init() {
        // 启动时检查更新
        await this.checkForUpdates();
        
        // 定期检查更新
        setInterval(() => {
            this.checkForUpdates();
        }, this.checkInterval);
        
        // 监听应用恢复事件
        document.addEventListener('visibilitychange', () => {
            if (!document.hidden) {
                this.checkForUpdates();
            }
        });
    }
    
    async checkForUpdates() {
        try {
            const updateInfo = await this.fetchUpdateInfo();
            
            if (this.shouldUpdate(updateInfo)) {
                await this.handleUpdate(updateInfo);
            }
        } catch (error) {
            console.error('检查更新失败:', error);
        }
    }
    
    async fetchUpdateInfo() {
        const response = await fetch(`${this.updateServerUrl}/check-update`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                currentVersion: this.currentVersion,
                platform: this.getPlatform(),
                deviceInfo: await this.getDeviceInfo()
            })
        });
        
        return response.json();
    }
    
    shouldUpdate(updateInfo) {
        const { latestVersion, minVersion, forceUpdate } = updateInfo;
        
        // 强制更新检查
        if (forceUpdate) return true;
        
        // 版本对比
        const versionDiff = this.compareVersion(latestVersion, this.currentVersion);
        
        // 最小版本要求
        if (minVersion && this.compareVersion(this.currentVersion, minVersion) < 0) {
            return true;
        }
        
        // 版本差距过大时强制更新
        if (versionDiff >= this.forceUpdateThreshold) {
            return true;
        }
        
        return versionDiff > 0;
    }
    
    async handleUpdate(updateInfo) {
        const { updateType, forceUpdate, updateSize, changeLog } = updateInfo;
        
        if (updateType === 'native') {
            // 原生更新，跳转到应用商店
            await this.showNativeUpdateDialog(updateInfo);
        } else if (updateType === 'web') {
            // Web资源热更新
            if (forceUpdate) {
                await this.showForceUpdateDialog(updateInfo);
            } else {
                await this.showOptionalUpdateDialog(updateInfo);
            }
        }
    }
    
    async showForceUpdateDialog(updateInfo) {
        return new Promise((resolve) => {
            const dialog = this.createUpdateDialog({
                title: '发现新版本',
                content: `
                    <div class="update-content">
                        <div class="version">版本 ${updateInfo.latestVersion}</div>
                        <div class="size">更新大小: ${this.formatSize(updateInfo.updateSize)}</div>
                        <div class="changelog">${updateInfo.changeLog}</div>
                    </div>
                `,
                buttons: [{
                    text: '立即更新',
                    primary: true,
                    action: async () => {
                        await this.performHotUpdate(updateInfo);
                        resolve();
                    }
                }]
            });
            
            dialog.show();
        });
    }
    
    async performHotUpdate(updateInfo) {
        const progressDialog = this.createProgressDialog();
        
        try {
            progressDialog.show();
            
            // 1. 下载更新包
            progressDialog.updateMessage('正在下载更新包...');
            const updatePackage = await this.downloadUpdate(updateInfo, (progress) => {
                progressDialog.updateProgress(progress * 0.7);
            });
            
            // 2. 验证更新包
            progressDialog.updateMessage('正在验证更新包...');
            const isValid = await this.validateUpdate(updatePackage);
            if (!isValid) {
                throw new Error('更新包验证失败');
            }
            progressDialog.updateProgress(0.8);
            
            // 3. 应用更新
            progressDialog.updateMessage('正在应用更新...');
            await this.applyUpdate(updatePackage);
            progressDialog.updateProgress(0.9);
            
            // 4. 清理旧资源
            await this.cleanupOldResources();
            progressDialog.updateProgress(1.0);
            
            // 5. 重新加载应用
            setTimeout(() => {
                location.reload();
            }, 1000);
            
        } catch (error) {
            console.error('热更新失败:', error);
            progressDialog.hide();
            this.showUpdateErrorDialog(error.message);
        }
    }
    
    async downloadUpdate(updateInfo, onProgress) {
        const response = await fetch(updateInfo.downloadUrl);
        const reader = response.body.getReader();
        const contentLength = +response.headers.get('Content-Length');
        
        let receivedLength = 0;
        const chunks = [];
        
        while (true) {
            const { done, value } = await reader.read();
            
            if (done) break;
            
            chunks.push(value);
            receivedLength += value.length;
            
            if (onProgress) {
                onProgress(receivedLength / contentLength);
            }
        }
        
        const allChunks = new Uint8Array(receivedLength);
        let position = 0;
        for (const chunk of chunks) {
            allChunks.set(chunk, position);
            position += chunk.length;
        }
        
        return allChunks;
    }
    
    async validateUpdate(updatePackage) {
        // 校验文件完整性
        const hash = await this.computeHash(updatePackage);
        const expectedHash = await this.getExpectedHash();
        
        return hash === expectedHash;
    }
    
    async applyUpdate(updatePackage) {
        // 解压更新包
        const files = await this.extractUpdatePackage(updatePackage);
        
        // 备份当前版本
        await this.backupCurrentVersion();
        
        // 应用新文件
        for (const file of files) {
            await this.writeFile(file.path, file.content);
        }
        
        // 更新版本信息
        await this.updateVersionInfo();
    }
}
```

**版本管理策略：**

```javascript
// 版本管理器
class VersionManager {
    constructor() {
        this.versionHistory = [];
        this.rollbackLimit = 3;
    }
    
    // 语义化版本比较
    compareVersion(v1, v2) {
        const parts1 = v1.split('.').map(Number);
        const parts2 = v2.split('.').map(Number);
        
        for (let i = 0; i < Math.max(parts1.length, parts2.length); i++) {
            const part1 = parts1[i] || 0;
            const part2 = parts2[i] || 0;
            
            if (part1 > part2) return 1;
            if (part1 < part2) return -1;
        }
        
        return 0;
    }
    
    // 生成差分包
    async generateDiffPackage(oldVersion, newVersion) {
        const oldFiles = await this.getVersionFiles(oldVersion);
        const newFiles = await this.getVersionFiles(newVersion);
        
        const diffPackage = {
            version: newVersion,
            baseVersion: oldVersion,
            changes: []
        };
        
        // 检查文件变更
        for (const [path, newContent] of Object.entries(newFiles)) {
            const oldContent = oldFiles[path];
            
            if (!oldContent) {
                // 新增文件
                diffPackage.changes.push({
                    type: 'add',
                    path,
                    content: newContent
                });
            } else if (oldContent !== newContent) {
                // 修改文件
                const patch = this.createPatch(oldContent, newContent);
                diffPackage.changes.push({
                    type: 'modify',
                    path,
                    patch
                });
            }
        }
        
        // 检查删除的文件
        for (const path of Object.keys(oldFiles)) {
            if (!newFiles[path]) {
                diffPackage.changes.push({
                    type: 'delete',
                    path
                });
            }
        }
        
        return diffPackage;
    }
    
    // 应用差分包
    async applyDiffPackage(diffPackage) {
        const backupId = await this.createBackup();
        
        try {
            for (const change of diffPackage.changes) {
                switch (change.type) {
                    case 'add':
                        await this.writeFile(change.path, change.content);
                        break;
                    case 'modify':
                        const currentContent = await this.readFile(change.path);
                        const newContent = this.applyPatch(currentContent, change.patch);
                        await this.writeFile(change.path, newContent);
                        break;
                    case 'delete':
                        await this.deleteFile(change.path);
                        break;
                }
            }
            
            // 记录版本历史
            this.versionHistory.push({
                version: diffPackage.version,
                timestamp: Date.now(),
                backupId
            });
            
            // 清理过期备份
            await this.cleanupOldBackups();
            
        } catch (error) {
            // 回滚操作
            await this.rollback(backupId);
            throw error;
        }
    }
    
    // 版本回滚
    async rollback(backupId) {
        const backup = await this.getBackup(backupId);
        
        for (const [path, content] of Object.entries(backup.files)) {
            await this.writeFile(path, content);
        }
        
        // 更新版本信息
        await this.updateVersionInfo(backup.version);
    }
}
```

**知识链：** 版本控制 → 差分算法 → 文件系统 → 网络下载 → 用户体验

### Q13: 混合应用如何实现离线功能和数据同步？

**答案：**
离线功能是混合应用的重要特性，需要考虑数据缓存、同步策略、冲突解决等问题。

**离线存储架构：**

```javascript
// 离线存储管理器
class OfflineStorageManager {
    constructor() {
        this.db = null;
        this.syncQueue = [];
        this.isOnline = navigator.onLine;
        
        this.init();
    }
    
    async init() {
        // 初始化IndexedDB
        await this.initDB();
        
        // 监听网络状态
        this.setupNetworkListeners();
        
        // 启动同步服务
        this.startSyncService();
    }
    
    async initDB() {
        return new Promise((resolve, reject) => {
            const request = indexedDB.open('OfflineAppDB', 1);
            
            request.onerror = () => reject(request.error);
            
            request.onsuccess = () => {
                this.db = request.result;
                resolve();
            };
            
            request.onupgradeneeded = (event) => {
                const db = event.target.result;
                
                // 创建数据表
                if (!db.objectStoreNames.contains('cache')) {
                    const cacheStore = db.createObjectStore('cache', { keyPath: 'key' });
                    cacheStore.createIndex('expiry', 'expiry', { unique: false });
                }
                
                if (!db.objectStoreNames.contains('syncQueue')) {
                    const syncStore = db.createObjectStore('syncQueue', { 
                        keyPath: 'id', 
                        autoIncrement: true 
                    });
                    syncStore.createIndex('timestamp', 'timestamp', { unique: false });
                }
                
                if (!db.objectStoreNames.contains('userData')) {
                    const userStore = db.createObjectStore('userData', { keyPath: 'id' });
                    userStore.createIndex('lastModified', 'lastModified', { unique: false });
                }
            };
        });
    }
    
    // 缓存数据
    async cacheData(key, data, ttl = 24 * 60 * 60 * 1000) {
        const transaction = this.db.transaction(['cache'], 'readwrite');
        const store = transaction.objectStore('cache');
        
        const cacheEntry = {
            key,
            data,
            timestamp: Date.now(),
            expiry: Date.now() + ttl
        };
        
        await store.put(cacheEntry);
    }
    
    // 获取缓存数据
    async getCachedData(key) {
        const transaction = this.db.transaction(['cache'], 'readonly');
        const store = transaction.objectStore('cache');
        const result = await store.get(key);
        
        if (!result) return null;
        
        // 检查是否过期
        if (result.expiry < Date.now()) {
            await this.removeCachedData(key);
            return null;
        }
        
        return result.data;
    }
    
    // 存储用户数据
    async storeUserData(data) {
        const transaction = this.db.transaction(['userData'], 'readwrite');
        const store = transaction.objectStore('userData');
        
        const userEntry = {
            ...data,
            lastModified: Date.now(),
            synced: this.isOnline
        };
        
        await store.put(userEntry);
        
        // 如果离线，添加到同步队列
        if (!this.isOnline) {
            await this.addToSyncQueue('UPDATE', 'userData', userEntry);
        }
        
        return userEntry;
    }
    
    // 添加到同步队列
    async addToSyncQueue(operation, table, data) {
        const transaction = this.db.transaction(['syncQueue'], 'readwrite');
        const store = transaction.objectStore('syncQueue');
        
        const syncEntry = {
            operation,
            table,
            data,
            timestamp: Date.now(),
            retryCount: 0
        };
        
        await store.add(syncEntry);
        this.syncQueue.push(syncEntry);
    }
    
    // 网络状态监听
    setupNetworkListeners() {
        window.addEventListener('online', () => {
            this.isOnline = true;
            this.onNetworkOnline();
        });
        
        window.addEventListener('offline', () => {
            this.isOnline = false;
            this.onNetworkOffline();
        });
    }
    
    async onNetworkOnline() {
        console.log('网络已连接，开始同步数据');
        
        // 显示同步状态
        this.showSyncStatus('正在同步数据...');
        
        try {
            await this.performSync();
            this.showSyncStatus('数据同步完成', 'success');
        } catch (error) {
            console.error('数据同步失败:', error);
            this.showSyncStatus('数据同步失败', 'error');
        }
    }
    
    async performSync() {
        const transaction = this.db.transaction(['syncQueue'], 'readwrite');
        const store = transaction.objectStore('syncQueue');
        const syncItems = await store.getAll();
        
        for (const item of syncItems) {
            try {
                await this.syncItem(item);
                await store.delete(item.id);
            } catch (error) {
                // 增加重试次数
                item.retryCount++;
                
                if (item.retryCount >= 3) {
                    console.error('同步项目失败，超过重试次数:', item);
                    await store.delete(item.id);
                } else {
                    await store.put(item);
                }
            }
        }
    }
    
    async syncItem(item) {
        const { operation, table, data } = item;
        
        switch (operation) {
            case 'CREATE':
                await this.syncCreate(table, data);
                break;
            case 'UPDATE':
                await this.syncUpdate(table, data);
                break;
            case 'DELETE':
                await this.syncDelete(table, data);
                break;
        }
    }
    
    async syncCreate(table, data) {
        const response = await fetch(`/api/${table}`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        });
        
        if (!response.ok) {
            throw new Error(`Sync create failed: ${response.statusText}`);
        }
        
        const result = await response.json();
        
        // 更新本地数据ID
        if (result.id !== data.id) {
            await this.updateLocalId(table, data.id, result.id);
        }
    }
    
    async syncUpdate(table, data) {
        const response = await fetch(`/api/${table}/${data.id}`, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data)
        });
        
        if (response.status === 409) {
            // 冲突解决
            await this.resolveConflict(table, data);
        } else if (!response.ok) {
            throw new Error(`Sync update failed: ${response.statusText}`);
        }
    }
}
```

**数据同步策略：**

```javascript
// 数据同步服务
class DataSyncService {
    constructor(storageManager) {
        this.storage = storageManager;
        this.conflictResolver = new ConflictResolver();
        this.syncStrategies = new Map();
        
        this.setupSyncStrategies();
    }
    
    setupSyncStrategies() {
        // 最后写入者获胜
        this.syncStrategies.set('last-write-wins', async (local, remote) => {
            return local.lastModified > remote.lastModified ? local : remote;
        });
        
        // 字段级合并
        this.syncStrategies.set('field-merge', async (local, remote) => {
            const merged = { ...remote };
            
            for (const [key, value] of Object.entries(local)) {
                if (key !== 'lastModified' && local.lastModified > remote.lastModified) {
                    merged[key] = value;
                }
            }
            
            merged.lastModified = Math.max(local.lastModified, remote.lastModified);
            return merged;
        });
        
        // 用户选择
        this.syncStrategies.set('user-choice', async (local, remote) => {
            return new Promise((resolve) => {
                this.showConflictDialog(local, remote, resolve);
            });
        });
    }
    
    async resolveConflict(table, localData) {
        try {
            // 获取服务端数据
            const response = await fetch(`/api/${table}/${localData.id}`);
            const remoteData = await response.json();
            
            // 获取同步策略
            const strategy = this.getStrategy(table);
            const resolvedData = await strategy(localData, remoteData);
            
            // 更新本地和远程数据
            await this.storage.storeUserData(resolvedData);
            
            const updateResponse = await fetch(`/api/${table}/${localData.id}`, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(resolvedData)
            });
            
            if (!updateResponse.ok) {
                throw new Error('Failed to update resolved data');
            }
            
        } catch (error) {
            console.error('冲突解决失败:', error);
            throw error;
        }
    }
    
    showConflictDialog(localData, remoteData, callback) {
        const dialog = document.createElement('div');
        dialog.className = 'conflict-dialog';
        dialog.innerHTML = `
            <div class="dialog-overlay">
                <div class="dialog-content">
                    <h3>数据冲突</h3>
                    <p>本地数据和服务器数据不一致，请选择要保留的版本：</p>
                    
                    <div class="data-comparison">
                        <div class="local-data">
                            <h4>本地版本</h4>
                            <pre>${JSON.stringify(localData, null, 2)}</pre>
                            <button class="btn-local">使用本地版本</button>
                        </div>
                        
                        <div class="remote-data">
                            <h4>服务器版本</h4>
                            <pre>${JSON.stringify(remoteData, null, 2)}</pre>
                            <button class="btn-remote">使用服务器版本</button>
                        </div>
                    </div>
                    
                    <div class="dialog-actions">
                        <button class="btn-merge">尝试合并</button>
                    </div>
                </div>
            </div>
        `;
        
        document.body.appendChild(dialog);
        
        dialog.querySelector('.btn-local').onclick = () => {
            document.body.removeChild(dialog);
            callback(localData);
        };
        
        dialog.querySelector('.btn-remote').onclick = () => {
            document.body.removeChild(dialog);
            callback(remoteData);
        };
        
        dialog.querySelector('.btn-merge').onclick = async () => {
            const mergeStrategy = this.syncStrategies.get('field-merge');
            const merged = await mergeStrategy(localData, remoteData);
            document.body.removeChild(dialog);
            callback(merged);
        };
    }
}
```

**离线功能实现：**

```javascript
// 离线功能管理器
class OfflineManager {
    constructor() {
        this.serviceWorker = null;
        this.cacheStrategy = 'cache-first';
        this.offlinePages = ['/offline.html'];
        
        this.init();
    }
    
    async init() {
        // 注册Service Worker
        if ('serviceWorker' in navigator) {
            try {
                this.serviceWorker = await navigator.serviceWorker.register('/sw.js');
                console.log('Service Worker注册成功');
            } catch (error) {
                console.error('Service Worker注册失败:', error);
            }
        }
        
        // 预缓存关键资源
        await this.precacheResources();
        
        // 设置离线处理
        this.setupOfflineHandling();
    }
    
    async precacheResources() {
        const resourcesToCache = [
            '/',
            '/offline.html',
            '/css/app.css',
            '/js/app.js',
            '/images/logo.png',
            '/api/config' // 配置数据
        ];
        
        if ('caches' in window) {
            const cache = await caches.open('app-cache-v1');
            await cache.addAll(resourcesToCache);
        }
    }
    
    setupOfflineHandling() {
        // 监听网络错误
        window.addEventListener('error', (event) => {
            if (event.target.tagName === 'IMG' && !navigator.onLine) {
                // 图片加载失败时显示占位符
                event.target.src = '/images/placeholder.png';
            }
        });
        
        // 拦截API请求
        this.interceptAPIRequests();
    }
    
    interceptAPIRequests() {
        // 重写fetch方法
        const originalFetch = window.fetch;
        
        window.fetch = async (url, options = {}) => {
            try {
                // 在线时正常请求
                if (navigator.onLine) {
                    return await originalFetch(url, options);
                }
                
                // 离线时从缓存获取
                if (url.startsWith('/api/')) {
                    const cached = await this.getCachedResponse(url);
                    if (cached) {
                        return new Response(JSON.stringify(cached), {
                            headers: { 'Content-Type': 'application/json' }
                        });
                    }
                }
                
                throw new Error('Network unavailable');
                
            } catch (error) {
                // 如果是POST/PUT请求，添加到同步队列
                if (['POST', 'PUT', 'DELETE'].includes(options.method)) {
                    await this.addToOfflineQueue(url, options);
                    
                    // 返回乐观响应
                    return new Response(JSON.stringify({ 
                        success: true, 
                        offline: true 
                    }), {
                        headers: { 'Content-Type': 'application/json' }
                    });
                }
                
                throw error;
            }
        };
    }
    
    async addToOfflineQueue(url, options) {
        const queueItem = {
            url,
            options,
            timestamp: Date.now()
        };
        
        const queue = await this.getOfflineQueue();
        queue.push(queueItem);
        
        localStorage.setItem('offline-queue', JSON.stringify(queue));
    }
    
    async processOfflineQueue() {
        const queue = await this.getOfflineQueue();
        const processedItems = [];
        
        for (const item of queue) {
            try {
                const response = await fetch(item.url, item.options);
                if (response.ok) {
                    processedItems.push(item);
                }
            } catch (error) {
                console.error('处理离线队列项目失败:', error);
            }
        }
        
        // 移除已处理的项目
        const remainingQueue = queue.filter(item => 
            !processedItems.includes(item)
        );
        
        localStorage.setItem('offline-queue', JSON.stringify(remainingQueue));
        
        return processedItems.length;
    }
}
```

**Service Worker实现：**

```javascript
// sw.js - Service Worker
const CACHE_NAME = 'app-cache-v1';
const OFFLINE_URL = '/offline.html';

// 缓存策略配置
const cacheStrategies = {
    '/api/': 'network-first',
    '/images/': 'cache-first',
    '/css/': 'cache-first',
    '/js/': 'cache-first'
};

self.addEventListener('install', (event) => {
    console.log('Service Worker installing...');
    
    event.waitUntil(
        caches.open(CACHE_NAME).then((cache) => {
            return cache.addAll([
                '/',
                OFFLINE_URL,
                '/css/app.css',
                '/js/app.js'
            ]);
        })
    );
    
    self.skipWaiting();
});

self.addEventListener('activate', (event) => {
    console.log('Service Worker activating...');
    
    event.waitUntil(
        caches.keys().then((cacheNames) => {
            return Promise.all(
                cacheNames.map((cacheName) => {
                    if (cacheName !== CACHE_NAME) {
                        return caches.delete(cacheName);
                    }
                })
            );
        })
    );
    
    return self.clients.claim();
});

self.addEventListener('fetch', (event) => {
    // 只处理GET请求
    if (event.request.method !== 'GET') {
        return;
    }
    
    const url = new URL(event.request.url);
    const strategy = getStrategy(url.pathname);
    
    event.respondWith(handleRequest(event.request, strategy));
});

function getStrategy(pathname) {
    for (const [pattern, strategy] of Object.entries(cacheStrategies)) {
        if (pathname.startsWith(pattern)) {
            return strategy;
        }
    }
    return 'network-first';
}

async function handleRequest(request, strategy) {
    switch (strategy) {
        case 'cache-first':
            return cacheFirst(request);
        case 'network-first':
            return networkFirst(request);
        case 'cache-only':
            return cacheOnly(request);
        case 'network-only':
            return networkOnly(request);
        default:
            return networkFirst(request);
    }
}

async function cacheFirst(request) {
    const cached = await caches.match(request);
    if (cached) {
        return cached;
    }
    
    try {
        const response = await fetch(request);
        if (response.status === 200) {
            const cache = await caches.open(CACHE_NAME);
            cache.put(request, response.clone());
        }
        return response;
    } catch {
        return caches.match(OFFLINE_URL);
    }
}

async function networkFirst(request) {
    try {
        const response = await fetch(request);
        if (response.status === 200) {
            const cache = await caches.open(CACHE_NAME);
            cache.put(request, response.clone());
        }
        return response;
    } catch {
        const cached = await caches.match(request);
        return cached || caches.match(OFFLINE_URL);
    }
}
```

**知识链：** 离线存储 → Service Worker → IndexedDB → 数据同步 → 冲突解决
