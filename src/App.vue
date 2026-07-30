<template>
  <div class="container">
    <header class="app-header">
      <h1>🦐🌶️フルコースプレイリストジェネレーター</h1>
      <p>メニューの空欄（白い枠）をクリックして直接文字を入力するか、フォームから編集できます。</p>
    </header>

    <div class="editor-layout">
      <!-- キャンバスエリア -->
      <div class="canvas-section">
        <div class="canvas-outer">
          <div class="canvas-wrapper" ref="wrapperEl">
            <canvas ref="canvasEl"></canvas>
          </div>
          <!-- スマホ（1カラム）用のダウンロード・シェアボタン -->
          <div class="mobile-actions">
            <button v-if="!canShare" @click="downloadImage" class="btn btn-primary">
              📥 画像をダウンロード
            </button>
            <button v-if="canShare" @click="shareImage" class="btn btn-secondary">
              📤 画像をシェア
            </button>
          </div>
        </div>
      </div>

      <!-- 操作フォームエリア -->
      <div class="form-section">
        <div class="card">
          <h2>📝 メニュー項目編集</h2>
          <div class="form-fields">
            <div v-for="(label, key) in textFields" :key="key" class="field-group">
              <label :for="key">{{ label }}</label>
              <textarea
                :id="key"
                v-model="textData[key]"
                @input="handleExternalInput(key)"
                class="form-control"
                placeholder="未入力"
                rows="2"
              ></textarea>
            </div>
          </div>

          <!-- PC用のダウンロードボタン -->
          <div class="actions pc-only-actions">
            <button @click="downloadImage" class="btn btn-primary">
              📥 画像をダウンロード
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, reactive, nextTick, computed } from 'vue';
import { Canvas, FabricImage, Textbox } from 'fabric';
import { useFont } from './composables/useFont';

const canvasEl = ref<HTMLCanvasElement | null>(null);
const { loadFont } = useFont();
const wrapperEl = ref<HTMLDivElement | null>(null);
let canvas: Canvas | null = null;

// 主菜は元画像に「えびチリ、はじめました」と固定で書かれているため入力から除外
const textFields = {
  chef: '料理長名（あなたのお名前）',
  appetizer: '前菜（冷菜）',
  soup: '湯（スープ）',
  staple: '主食（飯・麺）',
  dimsum: '点心（デザート）'
};

const textData = reactive<Record<string, string>>({
  chef: '料理長 エビ太郎',
  appetizer: '青春ゾンビィィズ',
  soup: 'ナチュメロらんでぶー',
  staple: 'HOT UP!!!',
  dimsum: '星の数え方'
});

const textObjects: Record<string, Textbox> = {};

// 枠の高さ（物理ピクセル数）に合わせてフォントサイズを自動調整する関数
const adjustFontSize = (key: string) => {
  const textbox = textObjects[key];
  if (!textbox) return;

  const config = positions[key as keyof typeof positions];
  const baseFontSize = config.fontSize;

  // 各項目の許容最大高さ（1200x1600解像度におけるピクセル数。白い枠の高さに合わせる）
  const maxHeight = key === 'chef' ? 120 : 105;

  // 1. まず最大のフォントサイズに設定する
  textbox.set('fontSize', baseFontSize);
  textbox.initDimensions();

  // 2. Textboxの高さが枠の許容高さを超える場合、超えなくなるまでフォントサイズを縮小する
  let currentFontSize = baseFontSize;
  const minFontSize = 18; // 最小フォントサイズ

  while (textbox.height > maxHeight && currentFontSize > minFontSize) {
    currentFontSize -= 1;
    textbox.set('fontSize', currentFontSize);
    textbox.initDimensions();
  }
};

// 1200 x 1600 の画像に対する完璧なピクセル精度での座標マッピング（画像解析データに基づく）
// 文字色はすべて #88000c に統一
const positions = {
  chef: { left: 551, top: 547, width: 650, fontSize: 45, color: '#88000c' },
  appetizer: { left: 829, top: 726, width: 520, fontSize: 45, color: '#88000c' },
  soup: { left: 829, top: 885, width: 520, fontSize: 45, color: '#88000c' },
  staple: { left: 829, top: 1202, width: 520, fontSize: 45, color: '#88000c' },
  dimsum: { left: 829, top: 1361, width: 520, fontSize: 45, color: '#88000c' }
};

onMounted(async () => {
  if (!canvasEl.value || !wrapperEl.value) return;

  // useFont を使用したフォント読み込み
  loadFont(document, {
    kitId: import.meta.env.VITE_ADOBE_FONTS_KIT_ID || 'scq3ugt',
    scriptTimeout: 3000,
    async: true,
    active: () => {
      if (canvas) {
        Object.values(textObjects).forEach((textbox) => {
          textbox.set('dirty', true);
        });
        canvas.renderAll();
      }
    },
    inactive: () => {
      console.warn('Fonts failed to load');
    }
  });

  // キャンバスを等倍解像度 (1200x1600) で初期化
  canvas = new Canvas(canvasEl.value, {
    width: 1200,
    height: 1600,
    selection: false, // 複数選択や範囲選択を無効化
    allowTouchScrolling: true, // タッチスクロールを許可する
  });

  // 背景画像のロード
  const imgElement = document.createElement('img');
  imgElement.src = './playlist.png';
  await new Promise((resolve, reject) => {
    imgElement.onload = resolve;
    imgElement.onerror = reject;
  });

  // 背景を通常のオブジェクトとして最背面に配置（確実な解像度追従と歪み防止のため）
  const bg = new FabricImage(imgElement, {
    left: 0,
    top: 0,
    originX: 'left',
    originY: 'top',
    selectable: false,
    evented: false, // イベントを受け取らない
  });
  canvas.add(bg);

  // テキストオブジェクトの作成と追加
  Object.keys(textFields).forEach((key) => {
    const config = positions[key as keyof typeof positions];

    const textbox = new Textbox(textData[key as keyof typeof textFields], {
      left: config.left,
      top: config.top,
      width: config.width,
      fontSize: config.fontSize,
      fill: config.color,
      // 第一候補に「秀英明朝 Pr6N (dnp-shuei-mincho-pr6n)」を指定。フォールバックに游明朝等を指定。
      //fontFamily: '"dnp-shuei-mincho-pr6n", "Yu Mincho", "YuMincho", "Hiragino Mincho ProN", "MS PMincho", serif',
      fontFamily: "'dnp-shuei-mincho-pr6', 'Yu Mincho', 'YuMincho', 'Hiragino Mincho ProN', 'MS PMincho', serif",
      fontWeight: '200',
      textAlign: 'center',
      originX: 'center', // 横方向の中心を left 座標に合わせる
      originY: 'center', // 縦方向の中心を top 座標に合わせる
      editable: true,

      // テキスト背景は透明
      backgroundColor: undefined,

      // 日本語の1文字単位での自動折り返しを有効化
      splitByGrapheme: true,
      lineHeight: 0.75, // 改行時の行間をきれいに維持

      // テキスト編集以外の操作を完全に制限
      lockMovementX: true,
      lockMovementY: true,
      lockRotation: true,
      lockScalingX: true,
      lockScalingY: true,
      lockUniScaling: true,
      hasControls: false,
      hasBorders: false,
      hoverCursor: 'text',
    });

    // キャンバス上で直接編集したときにVueのリアクティブデータへ同期
    textbox.on('changed', () => {
      textData[key] = textbox.text || '';
      adjustFontSize(key);
      canvas?.renderAll();
    });

    textObjects[key] = textbox;
    canvas?.add(textbox);

    // 初期状態でもフォントサイズを自動調整
    adjustFontSize(key);
  });

  // キャンバス上のクリック/タップイベントを処理して、白い枠の領域がタップされたら対応するTextboxにフォーカスする
  canvas.on('mouse:down', (opt) => {
    // Fabric.js v6 では opt.scenePoint からキャンバス上の等倍座標（1200x1600）が取得できます
    const pointer = opt.scenePoint;
    if (!pointer) return;

    const x = pointer.x;
    const y = pointer.y;

    console.log(`Canvas clicked at: x=${x.toFixed(1)}, y=${y.toFixed(1)}`);

    // 各入力項目の「白い枠」の判定領域（1200x1600座標系）
    // 押しやすさを考慮して、実際の白い枠よりも少し広めに判定領域（バッファ）を設定
    const areas = [
      {
        key: 'chef',
        minX: 200, maxX: 900,
        minY: 460, maxY: 630
      },
      {
        key: 'appetizer',
        minX: 530, maxX: 1120,
        minY: 650, maxY: 800
      },
      {
        key: 'soup',
        minX: 530, maxX: 1120,
        minY: 810, maxY: 960
      },
      {
        key: 'staple',
        minX: 530, maxX: 1120,
        minY: 1120, maxY: 1280
      },
      {
        key: 'dimsum',
        minX: 530, maxX: 1120,
        minY: 1290, maxY: 1440
      }
    ];

    const matchedArea = areas.find(area => x >= area.minX && x <= area.maxX && y >= area.minY && y <= area.maxY);

    if (matchedArea) {
      const textbox = textObjects[matchedArea.key];
      if (textbox && canvas) {
        // すでにアクティブなオブジェクトが同じであれば何もしない
        if (canvas.getActiveObject() === textbox && textbox.isEditing) {
          return;
        }

        // イベントが伝播してTextbox自体のクリックイベントと競合するのを防ぐため、少し遅延させてフォーカスする
        setTimeout(() => {
          if (!canvas || !textbox) return;
          canvas.setActiveObject(textbox);
          textbox.enterEditing();
          // カーソルを入力の最後に配置
          textbox.selectionStart = textbox.text.length;
          textbox.selectionEnd = textbox.text.length;
          canvas.renderAll();
        }, 50);
      }
    }
  });

  canvas.renderAll();

  // CSS transformを使用した完璧なスケーリングをDOM描画後に適用
  await nextTick();
  updateCanvasScale();
  window.addEventListener('resize', updateCanvasScale);
});

// 中身（1200pxのcanvas）の影響を受けない、ウインドウ幅やレイアウト幅に基づいた堅牢な縮小率計算
const updateCanvasScale = () => {
  if (!wrapperEl.value) return;

  const windowWidth = window.innerWidth;
  const isPC = windowWidth > 900;

  let containerWidth = 480; // デフォルト（PC時の最大幅）

  if (!isPC) {
    // 1カラム（スマホ）の時：
    // 画面幅から左右の余白（.containerのpadding分など、左右計20px）を引いた幅を基準にする
    const padding = windowWidth <= 600 ? 20 : 40;
    containerWidth = windowWidth - padding;

    // 最大幅はPC時と同じ480pxに制限し、スマホで巨大になりすぎないようにする
    if (containerWidth > 480) {
      containerWidth = 480;
    }
  } else {
    // 2カラム（PC）の時：
    // .editor-layout の幅からギャップ（40px）を引いて2等分した幅を算出し、最大480pxに制限する
    const layout = wrapperEl.value.closest('.editor-layout');
    if (layout) {
      const layoutWidth = layout.clientWidth;
      containerWidth = Math.min(480, (layoutWidth - 40) / 2);
    }
  }

  const scale = containerWidth / 1200;

  // Fabric.js が動的に生成するラッパー要素を取得
  const canvasContainer = wrapperEl.value.querySelector('.canvas-container') as HTMLElement;

  if (canvasContainer) {
    canvasContainer.style.transform = `scale(${scale})`;
    canvasContainer.style.transformOrigin = 'top left';
    wrapperEl.value.style.height = `${1600 * scale}px`;
    wrapperEl.value.style.width = `${1200 * scale}px`;
  }
};

// 外部インプットの入力イベントハンドラ
const handleExternalInput = (key: string) => {
  if (canvas && textObjects[key]) {
    textObjects[key].set('text', textData[key]);
    adjustFontSize(key);
    canvas.renderAll();
  }
};

// Data URL から Blob を作成する関数
const dataUrlToBlob = (dataUrl: string): Blob => {
  const arr = dataUrl.split(',');
  const mimeMatch = arr[0].match(/:(.*?);/);
  const mime = mimeMatch ? mimeMatch[1] : 'image/png';
  const bstr = atob(arr[1]);
  let n = bstr.length;
  const u8arr = new Uint8Array(n);
  while (n--) {
    u8arr[n] = bstr.charCodeAt(n);
  }
  return new Blob([u8arr], { type: mime });
};

// 画像のダウンロード
const downloadImage = () => {
  if (!canvas) return;

  // 編集中のアクティブな選択を解除して、不要なキャレット等を非表示にする
  canvas.discardActiveObject();
  canvas.renderAll();

  const dataURL = canvas.toDataURL({
    format: 'png',
    multiplier: 1,
  });

  const blob = dataUrlToBlob(dataURL);
  const blobUrl = URL.createObjectURL(blob);

  const link = document.createElement('a');
  link.href = blobUrl;
  link.download = `ebichilli_menu_${Date.now()}.png`;

  // DOMに追加してクリックし、その後削除する方式
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);

  // Safari等で即座に revoke するとダウンロードが失敗することがあるため、遅延実行する
  setTimeout(() => {
    URL.revokeObjectURL(blobUrl);
  }, 100);
};

// 共有機能の利用可否
const canShare = computed(() => {
  return typeof navigator !== 'undefined' && !!navigator.share && !!navigator.canShare;
});

// 画像の共有
const shareImage = async () => {
  if (!canvas) return;

  // 編集中のアクティブな選択を解除して、不要なキャレット等を非表示にする
  canvas.discardActiveObject();
  canvas.renderAll();

  const dataURL = canvas.toDataURL({
    format: 'png',
    multiplier: 1,
  });

  try {
    const res = await fetch(dataURL);
    const blob = await res.blob();
    const file = new File([blob], `ebichilli_menu_${Date.now()}.png`, { type: 'image/png' });

    const shareData = {
      title: '🦐🌶️フルコースプレイリスト',
      text: `${textData.chef} の🦐🌶️フルコースプレイリスト\n#えびチリはじめました #えびちゅう #私立恵比寿中学`,
      url: 'https://fukubaya.github.io/ebichilli/',
      files: [file],
    };

    if (navigator.canShare && navigator.canShare(shareData)) {
      await navigator.share(shareData);
    } else {
      alert('このブラウザでは共有機能がサポートされていないか、ファイル共有が許可されていません。');
    }
  } catch (error) {
    if (error instanceof Error && error.name === 'AbortError') {
      return;
    }
    console.error('共有エラー:', error);
    alert('共有中にエラーが発生しました。');
  }
};
</script>

<style>
* {
  box-sizing: border-box;
}

html, body {
  background-color: #fff8fa;
  margin: 0;
  padding: 0;
  overflow-x: hidden; /* 横スクロール・はみ出しを完全に防止 */
  width: 100%;
}

/* Fabric.js が生成する隠し textarea が画面外にはみ出して表示崩れを引き起こすのを防ぐ */
textarea[name="fabricTextarea"],
textarea[data-fabric="textarea"] {
  position: fixed !important;
  left: 0 !important;
  top: 0 !important;
  width: 1px !important;
  height: 1px !important;
  opacity: 0 !important;
}

/* Fabricコンテナのシャドウや角丸 */
.canvas-wrapper .canvas-container {
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
  position: absolute !important;
  top: 0;
  left: 0;
  transform-origin: top left;
  touch-action: pan-y !important; /* 縦スクロールを有効にする */
}

.canvas-wrapper .canvas-container canvas {
  touch-action: pan-y !important; /* 内部のcanvas要素にも適用 */
}
</style>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', Meiryo, sans-serif;
  color: #333;
}

@media (max-width: 600px) {
  .container {
    padding: 12px 10px; /* スマホ表示時の左右の余計な余白を削除・削減 */
  }
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
}

@media (max-width: 600px) {
  .app-header {
    margin-bottom: 16px;
  }
}

.app-header h1 {
  font-size: 2.2rem;
  color: #88000c;
  margin-bottom: 8px;
}

@media (max-width: 600px) {
  .app-header {
    margin-bottom: 8px;
  }
  .app-header h1 {
    font-size: 1.35rem; /* スマホでタイトルをよりスリムに */
    margin-top: 4px;
    margin-bottom: 4px;
  }
}

.app-header p {
  color: #666;
  font-size: 1rem;
}

@media (max-width: 600px) {
  .app-header p {
    font-size: 0.85rem; /* スマホで説明文をスリムに */
    line-height: 1.4;
  }
}

.editor-layout {
  display: grid;
  grid-template-columns: 1fr 1fr; /* 2カラム時は幅を揃える */
  gap: 40px;
  align-items: stretch; /* 高さを揃える */
  max-width: 1000px; /* 480px + 480px + 40px = 1000px */
  margin: 0 auto;
  width: 100%;
  min-width: 0;
}

@media (max-width: 900px) {
  .editor-layout {
    grid-template-columns: 1fr;
    gap: 24px;
  }
}

.canvas-section {
  display: flex;
  justify-content: center;
  width: 100%;
  min-width: 0;
  overflow: hidden; /* はみ出しを完全にシャットアウト */
}

.canvas-outer {
  width: 100%;
  max-width: 480px; /* 最大幅を制限 */
  min-width: 0;
  overflow: hidden; /* 内側のはみ出しをコンテナ内に収める */
}

@media (max-width: 900px) {
  .canvas-outer {
    max-width: 100%; /* 1カラムの時は画面いっぱいに広げる */
  }
}

.canvas-wrapper {
  width: 100%;
  position: relative;
  overflow: hidden;
  min-width: 0;
  aspect-ratio: 3 / 4; /* 1200x1600 canvas のアスペクト比 */
}

.form-section {
  width: 100%;
  display: flex;
  justify-content: center;
}

.card {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  border: 1px solid #eaeaea;
  width: 100%;
  max-width: 480px; /* 画像と最大幅を揃える */
  box-sizing: border-box;
}

@media (max-width: 600px) {
  .card {
    padding: 16px; /* スマホではカード内側の余白も少し削って入力しやすく */
  }
}

@media (min-width: 901px) {
  .card {
    aspect-ratio: 3 / 4; /* 画像と同一のアスペクト比に設定 */
    display: flex;
    flex-direction: column;
    height: 100%;
  }
}

.card h2 {
  font-size: 1.4rem;
  color: #2c3e50;
  margin-bottom: 20px;
  border-bottom: 2px solid #88000c;
  padding-bottom: 8px;
}

.form-fields {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 901px) {
  .form-fields {
    flex: 1;
    overflow-y: auto;
    padding-right: 8px; /* スクロールバー分の余白 */
  }

  /* スクロールバーのおしゃれなカスタマイズ */
  .form-fields::-webkit-scrollbar {
    width: 6px;
  }
  .form-fields::-webkit-scrollbar-track {
    background: #f7f7f7;
    border-radius: 3px;
  }
  .form-fields::-webkit-scrollbar-thumb {
    background: #ccc;
    border-radius: 3px;
  }
  .form-fields::-webkit-scrollbar-thumb:hover {
    background: #aaa;
  }
}

.field-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field-group label {
  font-size: 0.9rem;
  font-weight: bold;
  color: #4a5568;
}

.form-control {
  padding: 10px 14px;
  font-size: 1rem;
  border: 1.5px solid #cbd5e0;
  border-radius: 6px;
  transition: all 0.2s;
  font-family: inherit;
  resize: vertical;
  min-height: 44px;
}

.form-control:focus {
  outline: none;
  border-color: #88000c;
  box-shadow: 0 0 0 3px rgba(136, 0, 12, 0.15);
}

.mobile-actions {
  display: none; /* デフォルト（PC）では非表示 */
}

.mobile-actions .btn + .btn {
  margin-top: 10px;
}

@media (max-width: 900px) {
  .mobile-actions {
    display: block;
    margin-top: 16px;
    width: 100%;
  }
  .pc-only-actions {
    display: none; /* スマホ（1カラム）ではPC用ボタンを非表示に */
  }
}

.actions {
  margin-top: 28px;
}

.btn {
  display: block;
  width: 100%;
  padding: 14px;
  font-size: 1.1rem;
  font-weight: bold;
  text-align: center;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background: #88000c;
  color: #fff;
  box-shadow: 0 4px 12px rgba(136, 0, 12, 0.2);
}

.btn-primary:hover {
  background: #6b000a;
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(136, 0, 12, 0.3);
}

.btn-primary:active {
  transform: translateY(1px);
}

.btn-secondary {
  background: #2e7d32;
  color: #fff;
  box-shadow: 0 4px 12px rgba(46, 125, 50, 0.2);
}

.btn-secondary:hover {
  background: #1b5e20;
  transform: translateY(-1px);
  box-shadow: 0 6px 16px rgba(46, 125, 50, 0.3);
}

.btn-secondary:active {
  transform: translateY(1px);
}
</style>
