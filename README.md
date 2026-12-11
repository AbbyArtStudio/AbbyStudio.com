# AbbyStudio.com
<!DOCTYPE html>
<html lang="zh-HK">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>艾比畫室｜訂製畫作</title>
<style>
body{margin:0;font-family:"Noto Serif TC",serif;color:#2b2b2b;background:#faf8f5;line-height:1.8}
section{max-width:860px;margin:auto;padding:60px 24px}
h1{font-size:2.4rem;text-align:center}
h2{border-bottom:1px solid #ccc;padding-bottom:8px}
.steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:20px}
.card{background:#fff;padding:20px;border-radius:8px;box-shadow:0 2px 8px #0001}
.btn{display:block;width:100%;padding:14px;background:#2b2b2b;color:#fff;border:0;border-radius:6px;font-size:1rem}
input,textarea,select{width:100%;padding:10px;margin:6px 0 16px;border:1px solid #bbb;border-radius:6px;box-sizing:border-box}
.hero{text-align:center;background:#efe8de}
</style>
</head>
<body>
<section class="hero">
  <h1>獨一無二的訂製畫作</h1>
  <p>把你最珍貴的回憶,用刮刀技法化成永恆畫作。</p>
  <a href="#form" class="btn" style="max-width:240px;margin:auto;text-decoration:none">開始訂製</a>
</section>

<section>
  <h2>訂製流程</h2>
  <div class="steps">
    <div class="card"><h3>1. 個人諮詢</h3><p>分享你的故事、地點與情感。</p></div>
    <div class="card"><h3>2. 構思概念</h3><p>一同決定尺寸、色調、構圖。</p></div>
    <div class="card"><h3>3. 創作過程</h3><p>逐層創作,完成前提供預覽。</p></div>
    <div class="card"><h3>4. 完成交付</h3><p>上光、簽名、配木框。</p></div>
  </div>
</section>

<section>
  <h2>時間・費用・運送</h2>
  <p><b>製作時間:</b>4–8 星期</p>
  <p><b>包含:</b>諮詢、專屬作品、木框、真跡證書及編號、專業包裝</p>
  <p><b>運送:</b>香港寄出,海外約 7–14 日</p>
  <p><b>名額:</b>每月限 2 單</p>
</section>

<section id="form">
  <h2>訂製表單</h2>
  <form>
    <label>姓名</label><input required>
    <label>電郵</label><input type="email" required>
    <label>畫作尺寸</label>
    <select><option>小</option><option>中</option><option>大</option></select>
    <label>你想畫的故事</label><textarea rows="5"></textarea>
    <button class="btn">提交</button>
  </form>
</section>
</body>
</html>
