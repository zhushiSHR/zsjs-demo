ZSjs 示例站点 / ZSjs Example Site
版本 / Version: 0.1.0

内容
  index.html
  style.css
  assets/zsjs-demo.js
  favicon.svg
  LICENSE
  THIRD_PARTY_NOTICES.md

部署
  这是纯静态站点，无需后端。把本目录全部文件上传到任意静态托管即可，
  放在根目录或子目录均可（资源使用相对路径）。

本地预览（必须通过 HTTP 访问，不能直接双击 index.html）
  cd zsjs-demo-site
  python -m http.server 4173
  打开 http://127.0.0.1:4173/

  或使用任意静态服务器：
  npx serve .

运行要求
  - 支持 WebGL2 的现代浏览器
  - 建议开启硬件加速
  - 无外部 CDN、字体、图片或接口依赖
  - 首屏传输约 160 KB（gzip，取决于服务器压缩配置）

交互
  - 拖拽 / 触摸旋转
  - 滚轮 / 双指缩放
  - 右键 / Shift + 左键平移
  - 可切换质量预设、暂停渲染、重置视角

项目主页
  https://cnb.cool/shihaoran/ZSjs

许可
  ZSjs 使用 MIT License。
  本站点打包了 Three.js，第三方许可见 THIRD_PARTY_NOTICES.md。
