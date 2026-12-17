---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://alina07151025-oss.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://alina07151025-oss.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/alina07151025-oss/20261217
📝 **HackMD 筆記**：https://hackmd.io/@lrhhhhh/HyvGkMb-Qe
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:29:23

:::success
```tex!
【角色】你是熟悉 three.js 和p5.js網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來另外開一個書店 進入之後可以有簡單的加減乘除數學問答
【內容】40×40 草地、十字道路、多棟顏色不同的房子（方塊加四角錐屋頂 多邊形方塊與圓形屋頂）、多棵不同顏色的樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子 帶著一隻貓；遊戲在 game/index.html數學題目內容寫在math/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】滑鼠按到哪 主角就會走到哪裡方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>小鎮電玩店與書店</title>

  <!-- 設定 importmap，指向本機的 three.js，不使用外部 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>

  <style>
    /* 網頁全螢幕設定，隱藏捲軸並避免手機觸控反白 */
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #87ceeb;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    /* 3D 畫布填滿整個畫面 */
    #canvas-container {
      width: 100%;
      height: 100%;
      position: relative;
    }

    /* 畫面下方中央的互動提示文字（桌機預設） */
    #hint-bar {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(20, 20, 35, 0.85);
      color: #fff;
      padding: 10px 22px;
      border-radius: 999px;
      font-size: 18px;
      font-weight: bold;
      letter-spacing: 1px;
      border: 2px solid #ff4fd8;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
      display: none;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 畫面上方中央的過關橫幅 */
    #clear-banner {
      position: fixed;
      top: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(-120px);
      background: linear-gradient(135deg, #2b1055, #7597de);
      color: #fff8c5;
      padding: 14px 32px;
      border-radius: 16px;
      font-size: 22px;
      font-weight: bold;
      border: 3px solid #ffe066;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
      z-index: 30;
      transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none;
      white-space: nowrap;
    }
    #clear-banner.show {
      transform: translateX(-50%) translateY(0);
    }

    /* 進門與出門時的黑色淡入淡出轉場幕 */
    #fade-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s ease;
      z-index: 40;
    }
    #fade-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 覆蓋全螢幕的遊戲 / 數學問答 iframe */
    #game-iframe {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      border: none;
      background: #111;
      display: none;
      z-index: 50;
    }

    /* 手機觸控控制區：桌機預設隱藏，小螢幕或觸控裝置顯示 */
    #mobile-controls {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 25;
      display: none;
    }

    /* 左下角方向鍵十字排列 */
    #dpad {
      position: absolute;
      left: 20px;
      bottom: 24px;
      width: 150px;
      height: 150px;
      pointer-events: auto;
    }
    .dpad-btn {
      position: absolute;
      width: 48px;
      height: 48px;
      border-radius: 12px;
      border: 2px solid rgba(255, 255, 255, 0.8);
      background: rgba(25, 25, 45, 0.65);
      color: #fff;
      font-size: 22px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }
    .dpad-btn:active, .dpad-btn.pressed {
      background: rgba(255, 79, 216, 0.85);
      transform: scale(0.95);
    }
    #btn-up { top: 0; left: 51px; }
    #btn-down { bottom: 0; left: 51px; }
    #btn-left { top: 51px; left: 0; }
    #btn-right { top: 51px; right: 0; }

    /* 右下角圓形「E」開門按鈕 */
    #btn-action {
      position: absolute;
      right: 26px;
      bottom: 50px;
      width: 72px;
      height: 72px;
      border-radius: 50%;
      border: 3px solid #fff;
      background: rgba(255, 79, 216, 0.85);
      color: #fff;
      font-size: 28px;
      font-weight: bold;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
      pointer-events: auto;
    }
    #btn-action:active {
      transform: scale(0.92);
      background: #ff22a8;
    }

    /* 手機版（寬度小於等於 820px 或支援觸控螢幕） */
    @media (max-width: 820px), (hover: none) and (pointer: coarse) {
      #mobile-controls {
        display: block;
      }
      /* 手機時提示文字改放在畫面上方 */
      #hint-bar {
        bottom: auto;
        top: 18px;
        font-size: 16px;
        padding: 8px 18px;
      }
      #clear-banner {
        top: 66px;
        font-size: 18px;
        padding: 10px 20px;
      }
    }
  </style>
</head>
<body>
  <div id="canvas-container"></div>

  <!-- 提示文字、過關橫幅與轉場黑幕 -->
  <div id="hint-bar">按 E 開門</div>
  <div id="clear-banner">闖關完成！</div>
  <div id="fade-overlay"></div>

  <!-- 全螢幕遊戲與數學問答 iframe -->
  <iframe id="game-iframe" title="小遊戲"></iframe>

  <!-- 手機虛擬按鍵 -->
  <div id="mobile-controls">
    <div id="dpad">
      <button class="dpad-btn" id="btn-up" aria-label="往前">↑</button>
      <button class="dpad-btn" id="btn-down" aria-label="往後">↓</button>
      <button class="dpad-btn" id="btn-left" aria-label="左轉">←</button>
      <button class="dpad-btn" id="btn-right" aria-label="右轉">→</button>
    </div>
    <button id="btn-action" aria-label="開門">E</button>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 基本場景、相機與渲染器 ====================
    const container = document.getElementById('canvas-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 晴朗天空藍
    scene.fog = new THREE.Fog(0x87ceeb, 28, 65);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      150
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    renderer.shadowMap.type = THREE.PCFSoftShadowMap;
    container.appendChild(renderer.domElement);

    // 燈光設定：環境光 + 模擬太陽的方向光
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.72);
    scene.add(ambientLight);

    const sunLight = new THREE.DirectionalLight(0xfff7e6, 1.1);
    sunLight.position.set(18, 28, 16);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.set(2048, 2048);
    sunLight.shadow.camera.left = -26;
    sunLight.shadow.camera.right = 26;
    sunLight.shadow.camera.top = 26;
    sunLight.shadow.camera.bottom = -26;
    scene.add(sunLight);

    // ==================== 2. 工具函式：製作 CanvasTexture 招牌 ====================
    function createSignTexture(text, bgColor, textColor, borderColor) {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');

      // 背景底色
      ctx.fillStyle = bgColor;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      // 外框
      ctx.strokeStyle = borderColor;
      ctx.lineWidth = 12;
      ctx.strokeRect(10, 10, canvas.width - 20, canvas.height - 20);

      // 霓虹發光文字
      ctx.font = 'bold 64px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = textColor;
      ctx.shadowBlur = 18;
      ctx.fillStyle = textColor;
      ctx.fillText(text, canvas.width / 2, canvas.height / 2 + 4);

      const texture = new THREE.CanvasTexture(canvas);
      texture.needsUpdate = true;
      return texture;
    }

    // ==================== 3. 地面（40×40 草地）與十字道路 ====================
    const grassGeo = new THREE.PlaneGeometry(40, 40);
    const grassMat = new THREE.MeshLambertMaterial({ color: 0x6ab04c });
    const grass = new THREE.Mesh(grassGeo, grassMat);
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路
    const roadMat = new THREE.MeshLambertMaterial({ color: 0x4b4f58 });
    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.y = 0.02;
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 5), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.y = 0.025;
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    // 道路白色虛線標線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    for (let i = -18; i <= 18; i += 4) {
      if (Math.abs(i) < 3) continue;
      const stripeNS = new THREE.Mesh(new THREE.PlaneGeometry(0.25, 1.8), lineMat);
      stripeNS.rotation.x = -Math.PI / 2;
      stripeNS.position.set(0, 0.035, i);
      scene.add(stripeNS);

      const stripeEW = new THREE.Mesh(new THREE.PlaneGeometry(1.8, 0.25), lineMat);
      stripeEW.rotation.x = -Math.PI / 2;
      stripeEW.position.set(i, 0.035, 0);
      scene.add(stripeEW);
    }

    // 用來儲存所有不能穿過的障礙物（碰撞箱 AABB）
    const colliders = [];
    function addCollider(x, z, halfW, halfD) {
      colliders.push({
        minX: x - halfW,
        maxX: x + halfW,
        minZ: z - halfD,
        maxZ: z + halfD
      });
    }

    // ==================== 4. 建造一般房子（方塊＋四角錐屋頂 / 多邊形＋圓形屋頂） ====================
    function createPyramidHouse(x, z, width, depth, height, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const wall = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      wall.position.y = height / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      const roofHeight = 2.6;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(width, depth) * 0.78, roofHeight, 4),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      roof.position.y = height + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      scene.add(group);
      addCollider(x, z, width / 2 + 0.45, depth / 2 + 0.45);
    }

    function createPolygonDomeHouse(x, z, radius, height, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 六邊形柱體牆面
      const wall = new THREE.Mesh(
        new THREE.CylinderGeometry(radius, radius, height, 6),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      wall.position.y = height / 2;
      wall.castShadow = true;
      wall.receiveShadow = true;
      group.add(wall);

      // 圓形穹頂屋頂
      const dome = new THREE.Mesh(
        new THREE.SphereGeometry(radius * 1.02, 16, 12, 0, Math.PI * 2, 0, Math.PI / 2),
        new THREE.MeshLambertMaterial({ color: roofColor })
      );
      dome.position.y = height;
      dome.castShadow = true;
      group.add(dome);

      scene.add(group);
      addCollider(x, z, radius + 0.4, radius + 0.4);
    }

    // 在小鎮四周擺放多棟不同顏色與造型的房子
    createPyramidHouse(-11, 10, 5.5, 5, 3.8, 0xf6b93b, 0xe55039); // 黃牆紅頂方屋
    createPyramidHouse(11, 10, 5.5, 5, 4.0, 0x82ccdd, 0x3c6382);  // 藍牆深藍頂方屋
    createPolygonDomeHouse(-13, -12, 2.8, 3.6, 0xf8a5c2, 0xc44569); // 粉紅多邊形圓頂屋
    createPolygonDomeHouse(14, -12, 2.6, 3.4, 0xb8e994, 0x38ada9);  // 薄荷綠多邊形圓頂屋

    // ==================== 5. 建造「電玩店」（深紫色大房子 + 霓虹粉紅招牌 + 可開的門） ====================
    const shops = [];

    function createInteractiveShop(options) {
      const {
        id, x, z, width, height, depth,
        wallColor, trimColor, doorColor,
        signText, signBg, signTextColor, signBorder,
        targetUrl, clearLabel
      } = options;

      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 主建築本體
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(width, height, depth),
        new THREE.MeshLambertMaterial({ color: wallColor })
      );
      body.position.y = height / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 屋頂裝飾邊框
      const roofTrim = new THREE.Mesh(
        new THREE.BoxGeometry(width + 0.5, 0.5, depth + 0.5),
        new THREE.MeshLambertMaterial({ color: trimColor })
      );
      roofTrim.position.y = height + 0.25;
      roofTrim.castShadow = true;
      group.add(roofTrim);

      // 屋頂發光招牌（使用 CanvasTexture）
      const signTex = createSignTexture(signText, signBg, signTextColor, signBorder);
      const signMesh = new THREE.Mesh(
        new THREE.BoxGeometry(width * 0.88, 1.9, 0.35),
        new THREE.MeshBasicMaterial({ map: signTex })
      );
      signMesh.position.set(0, height + 1.5, depth / 2 - 0.1);
      group.add(signMesh);

      // 門口黑色門洞背景（門轉開後會看到裡面是暗的）
      const doorW = 1.8;
      const doorH = 2.8;
      const doorway = new THREE.Mesh(
        new THREE.PlaneGeometry(doorW, doorH),
        new THREE.MeshBasicMaterial({ color: 0x090910 })
      );
      doorway.position.set(0, doorH / 2, depth / 2 + 0.02);
      group.add(doorway);

      // 門軸群組（放在門洞左側邊緣，讓門繞著門邊旋轉）
      const doorPivot = new THREE.Group();
      doorPivot.position.set(-doorW / 2, 0, depth / 2 + 0.05);

      const doorMesh = new THREE.Mesh(
        new THREE.BoxGeometry(doorW, doorH, 0.16),
        new THREE.MeshLambertMaterial({ color: doorColor })
      );
      doorMesh.position.set(doorW / 2, doorH / 2, 0);
      doorMesh.castShadow = true;
      doorPivot.add(doorMesh);

      // 門把
      const knob = new THREE.Mesh(
        new THREE.SphereGeometry(0.11, 10, 10),
        new THREE.MeshLambertMaterial({ color: 0xffd700 })
      );
      knob.position.set(doorW - 0.3, 1.35, 0.12);
      doorPivot.add(knob);

      group.add(doorPivot);
      scene.add(group);

      // 建築本體碰撞箱
      addCollider(x, z, width / 2 + 0.45, depth / 2 + 0.45);

      // 門前座標（世界座標）
      const doorFrontPos = new THREE.Vector3(x, 0, z + depth / 2 + 1.2);
      const doorInsidePos = new THREE.Vector3(x, 0, z + depth / 2 - 0.4);

      shops.push({
        id,
        doorPivot,
        doorFrontPos,
        doorInsidePos,
        targetUrl,
        clearLabel,
        signText,
        doorAngle: 0
      });
    }

    // 電玩店（位於十字路左上方）
    createInteractiveShop({
      id: 'arcade',
      x: -7.5,
      z: -7.5,
      width: 7,
      height: 5.2,
      depth: 5.6,
      wallColor: 0x3b1f5e,        // 深紫色大房子
      trimColor: 0x5c2d91,
      doorColor: 0xff4fd8,
      signText: 'GAME 電玩店',
      signBg: '#1a0933',
      signTextColor: '#ff4fd8',   // 霓虹粉紅字
      signBorder: '#ff4fd8',
      targetUrl: './game/index.html',
      clearLabel: '闖關完成！'
    });

    // 書店（位於十字路右上方，進入後是數學加減乘除問答）
    createInteractiveShop({
      id: 'bookstore',
      x: 7.5,
      z: -7.5,
      width: 6.5,
      height: 4.8,
      depth: 5.2,
      wallColor: 0x2c5e4f,        // 墨綠色書店外觀
      trimColor: 0x8d6e63,
      doorColor: 0xd4a373,
      signText: 'BOOK 數學書店',
      signBg: '#1e352f',
      signTextColor: '#ffe066',   // 溫暖金黃字
      signBorder: '#ffe066',
      targetUrl: './math/index.html',
      clearLabel: '數學問答完成！'
    });

    // ==================== 6. 種植多棵不同顏色的樹 ====================
    function createTree(x, z, leafColor, scale = 1) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25 * scale, 0.35 * scale, 1.8 * scale, 8),
        new THREE.MeshLambertMaterial({ color: 0x6d4c41 })
      );
      trunk.position.y = 0.9 * scale;
      trunk.castShadow = true;
      group.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4 * scale, 3.0 * scale, 7),
        new THREE.MeshLambertMaterial({ color: leafColor })
      );
      leaves.position.y = 2.9 * scale;
      leaves.castShadow = true;
      group.add(leaves);

      scene.add(group);
      addCollider(x, z, 0.5 * scale, 0.5 * scale);
    }

    const treePositions = [
      [-17, 4, 0x2e7d32, 1.1],
      [-17, -4, 0x558b2f, 1.0],
      [-5, 16, 0x00897b, 1.15],
      [5, 16, 0x43a047, 0.95],
      [17, 4, 0xf9a825, 1.05],   // 金黃色秋樹
      [17, -4, 0xd84315, 1.0],   // 橘紅色楓樹
      [-4, -17, 0x66bb6a, 1.1],
      [4, -17, 0xef5350, 1.05],  // 紅葉樹
      [-16, 15, 0x388e3c, 1.2],
      [16, 15, 0x7cb342, 1.1]
    ];
    treePositions.forEach(([x, z, color, s]) => createTree(x, z, color, s));

    // ==================== 7. 建立主角（方塊身體、球形頭、圓柱手腳、紅帽子）與小貓 ====================
    const player = new THREE.Group();
    player.position.set(0, 0, 8);
    player.rotation.y = Math.PI; // 一開始面向北邊（看得到電玩店與書店）
    scene.add(player);

    // 身體（方塊）
    const bodyMesh = new THREE.Mesh(
      new THREE.BoxGeometry(0.8, 1.0, 0.5),
      new THREE.MeshLambertMaterial({ color: 0x3498db })
    );
    bodyMesh.position.y = 1.1;
    bodyMesh.castShadow = true;
    player.add(bodyMesh);

    // 頭（球形）
    const headMesh = new THREE.Mesh(
      new THREE.SphereGeometry(0.42, 16, 16),
      new THREE.MeshLambertMaterial({ color: 0xffdbac })
    );
    headMesh.position.y = 2.0;
    headMesh.castShadow = true;
    player.add(headMesh);

    // 眼睛（讓正面方向更清楚）
    const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
    const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.06, 8, 8), eyeMat);
    leftEye.position.set(-0.14, 2.05, 0.36);
    const rightEye = leftEye.clone();
    rightEye.position.x = 0.14;
    player.add(leftEye, rightEye);

    // 紅色帽子（帽冠 + 帽簷）
    const hatMat = new THREE.MeshLambertMaterial({ color: 0xe74c3c });
    const hatTop = new THREE.Mesh(new THREE.CylinderGeometry(0.4, 0.44, 0.35, 16), hatMat);
    hatTop.position.y = 2.4;
    hatTop.castShadow = true;
    const hatBrim = new THREE.Mesh(new THREE.BoxGeometry(0.65, 0.08, 0.4), hatMat);
    hatBrim.position.set(0, 2.25, 0.32);
    player.add(hatTop, hatBrim);

    // 手腳（圓柱體，用 Group 當肩/髖關節方便擺動）
    const armGeo = new THREE.CylinderGeometry(0.12, 0.12, 0.75, 10);
    const legGeo = new THREE.CylinderGeometry(0.14, 0.14, 0.65, 10);
    const skinMat = new THREE.MeshLambertMaterial({ color: 0xffdbac });
    const pantsMat = new THREE.MeshLambertMaterial({ color: 0x2c3e50 });

    const leftArmPivot = new THREE.Group();
    leftArmPivot.position.set(-0.55, 1.5, 0);
    const leftArm = new THREE.Mesh(armGeo, skinMat);
    leftArm.position.y = -0.35;
    leftArm.castShadow = true;
    leftArmPivot.add(leftArm);
    player.add(leftArmPivot);

    const rightArmPivot = new THREE.Group();
    rightArmPivot.position.set(0.55, 1.5, 0);
    const rightArm = new THREE.Mesh(armGeo, skinMat);
    rightArm.position.y = -0.35;
    rightArm.castShadow = true;
    rightArmPivot.add(rightArm);
    player.add(rightArmPivot);

    const leftLegPivot = new THREE.Group();
    leftLegPivot.position.set(-0.22, 0.65, 0);
    const leftLeg = new THREE.Mesh(legGeo, pantsMat);
    leftLeg.position.y = -0.32;
    leftLeg.castShadow = true;
    leftLegPivot.add(leftLeg);
    player.add(leftLegPivot);

    const rightLegPivot = new THREE.Group();
    rightLegPivot.position.set(0.22, 0.65, 0);
    const rightLeg = new THREE.Mesh(legGeo, pantsMat);
    rightLeg.position.y = -0.32;
    rightLeg.castShadow = true;
    rightLegPivot.add(rightLeg);
    player.add(rightLegPivot);

    // 跟著主角的小貓
    const cat = new THREE.Group();
    const catBodyMat = new THREE.MeshLambertMaterial({ color: 0xffa726 }); // 橘貓
    const catBody = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.3, 0.6), catBodyMat);
    catBody.position.y = 0.25;
    catBody.castShadow = true;
    cat.add(catBody);

    const catHead = new THREE.Mesh(new THREE.SphereGeometry(0.22, 12, 12), catBodyMat);
    catHead.position.set(0, 0.48, 0.32);
    catHead.castShadow = true;
    cat.add(catHead);

    const earGeo = new THREE.ConeGeometry(0.08, 0.16, 4);
    const leftEar = new THREE.Mesh(earGeo, catBodyMat);
    leftEar.position.set(-0.12, 0.68, 0.3);
    const rightEar = leftEar.clone();
    rightEar.position.x = 0.12;
    cat.add(leftEar, rightEar);

    const catTail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.4, 8), catBodyMat);
    catTail.position.set(0, 0.42, -0.32);
    catTail.rotation.x = -0.5;
    cat.add(catTail);

    cat.position.set(1.2, 0, 9);
    scene.add(cat);

    // ==================== 8. 操作狀態（鍵盤、手機按鈕、滑鼠點擊移動） ====================
    const keys = { up: false, down: false, left: false, right: false };
    let clickTarget = null; // 滑鼠點擊地面後的目標點

    const raycaster = new THREE.Raycaster();
    const mouse = new THREE.Vector2();

    // 滑鼠按到哪，主角就走到哪裡
    renderer.domElement.addEventListener('pointerdown', (e) => {
      if (state !== 'playing') return;
      mouse.x = (e.clientX / window.innerWidth) * 2 - 1;
      mouse.y = -(e.clientY / window.innerHeight) * 2 + 1;
      raycaster.setFromCamera(mouse, camera);
      const hits = raycaster.intersectObject(grass);
      if (hits.length > 0) {
        const pt = hits[0].point;
        clickTarget = new THREE.Vector3(
          THREE.MathUtils.clamp(pt.x, -19, 19),
          0,
          THREE.MathUtils.clamp(pt.z, -19, 19)
        );
      }
    });

    // 鍵盤監聽（WASD 與方向鍵）
    window.addEventListener('keydown', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') { keys.up = true; clickTarget = null; }
      if (k === 'arrowdown' || k === 's') { keys.down = true; clickTarget = null; }
      if (k === 'arrowleft' || k === 'a') { keys.left = true; clickTarget = null; }
      if (k === 'arrowright' || k === 'd') { keys.right = true; clickTarget = null; }
      if (k === 'e' && state === 'playing' && nearbyShop) {
        startEnterShop(nearbyShop);
      }
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') keys.up = false;
      if (k === 'arrowdown' || k === 's') keys.down = false;
      if (k === 'arrowleft' || k === 'a') keys.left = false;
      if (k === 'arrowright' || k === 'd') keys.right = false;
    });

    // 手機按鈕綁定
    function bindHoldButton(id, dir) {
      const btn = document.getElementById(id);
      const down = (e) => {
        e.preventDefault();
        e.stopPropagation();
        keys[dir] = true;
        clickTarget = null;
        btn.classList.add('pressed');
      };
      const up = (e) => {
        e.preventDefault();
        e.stopPropagation();
        keys[dir] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', down);
      btn.addEventListener('pointerup', up);
      btn.addEventListener('pointercancel', up);
      btn.addEventListener('pointerleave', up);
    }
    bindHoldButton('btn-up', 'up');
    bindHoldButton('btn-down', 'down');
    bindHoldButton('btn-left', 'left');
    bindHoldButton('btn-right', 'right');

    document.getElementById('btn-action').addEventListener('pointerdown', (e) => {
      e.preventDefault();
      e.stopPropagation();
      if (state === 'playing' && nearbyShop) {
        startEnterShop(nearbyShop);
      }
    });

    // ==================== 9. 碰撞檢查 ====================
    function isBlocked(x, z) {
      // 限制在 40x40 小鎮範圍內（留 1 公尺邊界）
      if (x < -19 || x > 19 || z < -19 || z > 19) return true;
      for (const box of colliders) {
        if (x > box.minX && x < box.maxX && z > box.minZ && z < box.maxZ) {
          return true;
        }
      }
      return false;
    }

    // ==================== 10. 進出電玩店 / 書店狀態機與 postMessage ====================
    const hintBar = document.getElementById('hint-bar');
    const clearBanner = document.getElementById('clear-banner');
    const fadeOverlay = document.getElementById('fade-overlay');
    const gameIframe = document.getElementById('game-iframe');

    let state = 'playing'; // playing | entering | in-game | exiting
    let nearbyShop = null;
    let activeShop = null;
    let stateTimer = 0;

    function startEnterShop(shop) {
      activeShop = shop;
      state = 'entering';
      stateTimer = 0;
      clickTarget = null;
      hintBar.style.display = 'none';
      // 面向門口
      player.lookAt(shop.doorInsidePos.x, 0, shop.doorInsidePos.z);
    }

    // 收到 iframe 傳回來的過關訊息
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || !data.type) return;

      if (data.type === 'game-cleared' && state === 'in-game' && activeShop) {
        const score = typeof data.score === 'number' ? data.score : 0;
        const total = typeof data.total === 'number' ? data.total : 3;

        // 關掉遊戲畫面並回到小鎮
        gameIframe.style.display = 'none';
        gameIframe.src = 'about:blank';
        fadeOverlay.classList.remove('active');

        // 主角準備從門裡跑出來
        player.position.copy(activeShop.doorInsidePos);
        player.rotation.y = 0; // 面向南方（店外）
        state = 'exiting';
        stateTimer = 0;

        // 顯示過關橫幅
        clearBanner.textContent = `${activeShop.clearLabel} 得分 ${score} / ${total}`;
        clearBanner.classList.add('show');
        setTimeout(() => {
          clearBanner.classList.remove('show');
        }, 4500);
      }
    });

    // ==================== 11. 主迴圈（動畫、移動、相機跟隨） ====================
    const clock = new THREE.Clock();
    let walkTime = 0;

    function animate() {
      requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);

      let isMoving = false;

      if (state === 'playing') {
        const moveSpeed = 6.5;
        const turnSpeed = 2.6;

        // 左右鍵轉彎
        if (keys.left) player.rotation.y += turnSpeed * dt;
        if (keys.right) player.rotation.y -= turnSpeed * dt;

        // 前後鍵移動
        let moveDir = 0;
        if (keys.up) moveDir += 1;
        if (keys.down) moveDir -= 1;

        if (moveDir !== 0) {
          const nextX = player.position.x + Math.sin(player.rotation.y) * moveSpeed * moveDir * dt;
          const nextZ = player.position.z + Math.cos(player.rotation.y) * moveSpeed * moveDir * dt;
          if (!isBlocked(nextX, player.position.z)) player.position.x = nextX;
          if (!isBlocked(player.position.x, nextZ)) player.position.z = nextZ;
          isMoving = true;
        } else if (clickTarget) {
          // 滑鼠點擊自動走過去
          const dx = clickTarget.x - player.position.x;
          const dz = clickTarget.z - player.position.z;
          const dist = Math.hypot(dx, dz);
          if (dist > 0.25) {
            const targetAngle = Math.atan2(dx, dz);
            player.rotation.y = targetAngle;
            const nextX = player.position.x + (dx / dist) * moveSpeed * dt;
            const nextZ = player.position.z + (dz / dist) * moveSpeed * dt;
            if (!isBlocked(nextX, nextZ)) {
              player.position.x = nextX;
              player.position.z = nextZ;
              isMoving = true;
            } else {
              clickTarget = null; // 撞到東西就停住
            }
          } else {
            clickTarget = null;
          }
        }

        // 檢查是否靠近任何一家店的門口（2 公尺內）
        nearbyShop = null;
        for (const shop of shops) {
          if (player.position.distanceTo(shop.doorFrontPos) <= 2.2) {
            nearbyShop = shop;
            break;
          }
        }
        if (nearbyShop) {
          hintBar.textContent = `按 E 開門（${nearbyShop.signText}）`;
          hintBar.style.display = 'block';
        } else {
          hintBar.style.display = 'none';
        }
      } else if (state === 'entering' && activeShop) {
        stateTimer += dt;
        // 1. 門繞著門邊轉開
        activeShop.doorAngle = Math.min(activeShop.doorAngle + dt * 2.4, Math.PI * 0.55);
        activeShop.doorPivot.rotation.y = -activeShop.doorAngle;

        // 2. 門開一半後主角自動走進門裡
        if (stateTimer > 0.35) {
          player.position.lerp(activeShop.doorInsidePos, dt * 4);
          isMoving = true;
        }
        // 3. 畫面變黑
        if (stateTimer > 0.9) {
          fadeOverlay.classList.add('active');
        }
        // 4. 顯示對應的遊戲 iframe 並讓它取得鍵盤焦點
        if (stateTimer > 1.35) {
          state = 'in-game';
          gameIframe.src = activeShop.targetUrl;
          gameIframe.style.display = 'block';
          gameIframe.onload = () => {
            gameIframe.focus();
            if (gameIframe.contentWindow) gameIframe.contentWindow.focus();
          };
        }
      } else if (state === 'exiting' && activeShop) {
        stateTimer += dt;
        isMoving = true;
        // 主角從門裡往外跑
        const exitTarget = activeShop.doorFrontPos.clone().add(new THREE.Vector3(0, 0, 1.4));
        player.position.lerp(exitTarget, dt * 4.5);

        // 跳一下並舉起雙手慶祝
        const jumpProgress = Math.min(stateTimer / 0.9, 1);
        player.position.y = Math.sin(jumpProgress * Math.PI) * 1.1;
        leftArmPivot.rotation.x = -Math.PI * 0.85;
        rightArmPivot.rotation.x = -Math.PI * 0.85;

        // 跑出來後慢慢把門關上，恢復自由行走
        if (stateTimer > 1.0) {
          player.position.y = 0;
          activeShop.doorAngle = Math.max(activeShop.doorAngle - dt * 2.2, 0);
          activeShop.doorPivot.rotation.y = -activeShop.doorAngle;
          if (activeShop.doorAngle <= 0.01) {
            activeShop.doorPivot.rotation.y = 0;
            state = 'playing';
            activeShop = null;
          }
        }
      }

      // 手腳擺動動畫（排除正在舉手慶祝的時候）
      if (state !== 'exiting') {
        if (isMoving) {
          walkTime += dt * 11;
          const swing = Math.sin(walkTime) * 0.6;
          leftArmPivot.rotation.x = swing;
          rightArmPivot.rotation.x = -swing;
          leftLegPivot.rotation.x = -swing;
          rightLegPivot.rotation.x = swing;
        } else {
          leftArmPivot.rotation.x *= 0.8;
          rightArmPivot.rotation.x *= 0.8;
          leftLegPivot.rotation.x *= 0.8;
          rightLegPivot.rotation.x *= 0.8;
        }
      }

      // 小貓跟隨主角（保持一小段距離）
      const catTarget = player.position.clone().add(new THREE.Vector3(1.1, 0, 1.0));
      const catDist = cat.position.distanceTo(catTarget);
      if (catDist > 0.35) {
        cat.lookAt(catTarget.x, cat.position.y, catTarget.z);
        cat.position.lerp(catTarget, dt * 3.5);
        catTail.rotation.z = Math.sin(clock.elapsedTime * 8) * 0.35;
      }

      // 相機在主角後上方平滑跟隨
      const camOffset = new THREE.Vector3(
        -Math.sin(player.rotation.y) * 7.5,
        4.6,
        -Math.cos(player.rotation.y) * 7.5
      );
      const desiredCamPos = player.position.clone().add(camOffset);
      camera.position.lerp(desiredCamPos, dt * 6);
      camera.lookAt(player.position.x, player.position.y + 1.5, player.position.z);

      renderer.render(scene, camera);
    }

    // 視窗縮放自適應
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    animate();
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:28:15）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
