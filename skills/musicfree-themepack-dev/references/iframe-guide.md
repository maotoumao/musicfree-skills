# 动态背景（iframe）

适合粒子、流动渐变、视频等动态效果。

## 工作方式

- `config.json` 声明 `"iframe": { "app": "@/iframes/app.html" }`（也可以是 `http(s)` 地址）
- 应用在主窗口铺一个全屏 iframe：位于 `body` 背景（`--color-bg-base`、`--bg-image`）之上、界面之下，不接收鼠标事件
- iframe 带 `sandbox="allow-scripts"`：可以运行脚本、使用 Canvas / WebGL / CSS 动画 / `<video>`（允许自动播放）；不能访问主窗口，不能使用 localStorage / sessionStorage
- 主题包内的 HTML 是读取后注入的，**相对路径无法解析**：引用主题包里的脚本、图片、视频都要写成 `@/` 路径（如 `<script src="@/iframes/main.js">`、`<video src="@/imgs/bg.mp4">`）
- 不要依赖网络资源（CDN、在线字体），离线时背景会失效
- 有 `blurHash` 时，iframe 加载完成前先显示由它解码出的模糊占位图

## 与主题 CSS 的配合

- iframe 背景不透明时，把 `--bg-image` 设为 `none`，避免两层背景叠加
- iframe 页面背景设为 `transparent` 时，底层的 `--color-bg-base` 和 `--bg-image` 会透出来
- 侧边栏、播放栏等半透明背景会让动态背景隐约透出，调整这些变量的透明度可以控制透出程度

## 性能要求

动态背景在应用运行期间一直渲染：

- 用 `requestAnimationFrame` 并限制在 30fps
- 页面不可见时（`visibilitychange`）暂停
- Canvas 尺寸不超过窗口尺寸；粒子数量控制在百个以内
- CSS 动画只改 `transform` / `opacity`
- 不引入大型库

## 示例：粒子

```html
<!DOCTYPE html>
<html>
<head>
<style>
    * { margin: 0; padding: 0; }
    body { overflow: hidden; background: transparent; }
    canvas { display: block; }
</style>
</head>
<body>
<canvas id="c"></canvas>
<script>
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
function resize() {
    canvas.width = innerWidth;
    canvas.height = innerHeight;
}
addEventListener('resize', resize);
resize();

const particles = Array.from({ length: 60 }, () => ({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    vx: (Math.random() - 0.5) * 0.5,
    vy: (Math.random() - 0.5) * 0.5,
    r: Math.random() * 2 + 1,
    a: Math.random() * 0.5 + 0.1,
}));

const FRAME = 1000 / 30;
let last = 0;
let paused = false;
document.addEventListener('visibilitychange', () => { paused = document.hidden; });

function draw(t) {
    requestAnimationFrame(draw);
    if (paused || t - last < FRAME) return;
    last = t;
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    for (const p of particles) {
        p.x = (p.x + p.vx + canvas.width) % canvas.width;
        p.y = (p.y + p.vy + canvas.height) % canvas.height;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(255, 255, 255, ${p.a})`; // 改成与主题协调的颜色
        ctx.fill();
    }
}
requestAnimationFrame(draw);
</script>
</body>
</html>
```

## 生成 blurHash

用一张能代表动态背景整体色调的截图生成：

```bash
npm install blurhash sharp
```

```javascript
const { encode } = require('blurhash');
const sharp = require('sharp');

sharp('screenshot.png')
    .raw()
    .ensureAlpha()
    .resize(32, 32, { fit: 'inside' })
    .toBuffer({ resolveWithObject: true })
    .then(({ data, info }) => {
        console.log(encode(new Uint8ClampedArray(data), info.width, info.height, 4, 3));
    });
```

把输出的字符串填入 `config.json` 的 `blurHash`。
