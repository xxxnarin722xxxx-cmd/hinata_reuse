[index.html](https://github.com/user-attachments/files/29154820/index.html)
<!DOCTYPE html><html lang="ja"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>ひなたリユース｜横浜エリア 出張買取・お庭のお手入れ</title></head><body>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700;900&family=M+PLUS+Rounded+1c:wght@400;700;900&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --orange: #F47B20;
    --orange-light: #FFF3E8;
    --orange-dark: #C05E0A;
    --green: #4CAF50;
    --green-light: #E8F5E9;
    --pink: #E91E8C;
    --yellow: #FFF8DC;
    --text: #333;
    --text-sub: #666;
    --white: #fff;
    --radius: 12px;
  }

  .hp-wrap {
    font-family: 'Noto Sans JP', sans-serif;
    color: var(--text);
    background: #fafafa;
    max-width: 900px;
    margin: 0 auto;
    font-size: 14px;
    line-height: 1.7;
  }

  /* ======= HEADER ======= */
  .hp-header {
    background: var(--white);
    border-bottom: 3px solid var(--orange);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 24px;
    position: sticky;
    top: 0;
    z-index: 100;
  }
  .hp-logo {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .hp-logo-icon {
    width: 44px;
    height: 44px;
    background: linear-gradient(135deg, var(--orange), #FFC107);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 22px;
  }
  .hp-logo-text {
    font-family: 'M PLUS Rounded 1c', sans-serif;
    font-size: 20px;
    font-weight: 900;
    color: var(--orange);
    line-height: 1.2;
  }
  .hp-logo-sub {
    font-size: 10px;
    color: var(--text-sub);
    font-weight: 400;
  }
  .hp-header-tel {
    text-align: right;
  }
  .hp-tel-label {
    font-size: 10px;
    color: var(--text-sub);
  }
  .hp-tel-num {
    font-size: 22px;
    font-weight: 700;
    color: var(--orange);
    letter-spacing: 1px;
  }

  /* NAV */
  .hp-nav {
    background: var(--orange);
    display: flex;
    justify-content: center;
    gap: 0;
    overflow-x: auto;
  }
  .hp-nav a {
    color: var(--white);
    text-decoration: none;
    font-size: 13px;
    font-weight: 500;
    padding: 10px 18px;
    display: block;
    white-space: nowrap;
    transition: background 0.2s;
  }
  .hp-nav a:hover { background: var(--orange-dark); }

  /* ======= HERO ======= */
  .hp-hero {
    background: linear-gradient(135deg, #FFF8DC 0%, #FFE8CC 60%, #FFF3E8 100%);
    padding: 40px 24px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .hp-hero::before {
    content: '🌸';
    position: absolute;
    font-size: 60px;
    top: 10px;
    left: 20px;
    opacity: 0.3;
  }
  .hp-hero::after {
    content: '🌼';
    position: absolute;
    font-size: 50px;
    bottom: 10px;
    right: 30px;
    opacity: 0.3;
  }
  .hp-hero-badge {
    display: inline-block;
    background: var(--orange);
    color: var(--white);
    font-size: 12px;
    font-weight: 700;
    padding: 4px 16px;
    border-radius: 20px;
    margin-bottom: 12px;
  }
  .hp-hero h1 {
    font-family: 'M PLUS Rounded 1c', sans-serif;
    font-size: 28px;
    font-weight: 900;
    color: var(--text);
    line-height: 1.4;
    margin-bottom: 8px;
  }
  .hp-hero h1 span {
    color: var(--orange);
  }
  .hp-hero-sub {
    font-size: 15px;
    color: var(--text-sub);
    margin-bottom: 24px;
  }
  .hp-hero-points {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    margin-bottom: 28px;
  }
  .hp-hero-point {
    background: var(--white);
    border: 2px solid var(--orange);
    border-radius: 8px;
    padding: 8px 16px;
    font-size: 13px;
    font-weight: 700;
    color: var(--orange);
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .hp-cta-buttons {
    display: flex;
    gap: 12px;
    justify-content: center;
    flex-wrap: wrap;
  }
  .btn-orange {
    background: var(--orange);
    color: var(--white);
    border: none;
    border-radius: 40px;
    font-size: 15px;
    font-weight: 700;
    padding: 14px 32px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .btn-line {
    background: #06C755;
    color: var(--white);
    border: none;
    border-radius: 40px;
    font-size: 15px;
    font-weight: 700;
    padding: 14px 32px;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  /* ======= SECTION COMMON ======= */
  .hp-section {
    padding: 40px 24px;
  }
  .hp-section-alt {
    background: var(--orange-light);
  }
  .hp-section-title {
    text-align: center;
    margin-bottom: 28px;
  }
  .hp-section-title h2 {
    font-family: 'M PLUS Rounded 1c', sans-serif;
    font-size: 22px;
    font-weight: 900;
    color: var(--text);
    position: relative;
    display: inline-block;
    padding-bottom: 8px;
  }
  .hp-section-title h2::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 50%;
    transform: translateX(-50%);
    width: 60px;
    height: 3px;
    background: var(--orange);
    border-radius: 2px;
  }
  .hp-section-title h2 span {
    color: var(--orange);
  }
  .hp-section-title p {
    color: var(--text-sub);
    font-size: 13px;
    margin-top: 8px;
  }

  /* ======= FEATURES ======= */
  .hp-features {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
  }
  .hp-feature-card {
    background: var(--white);
    border-radius: var(--radius);
    padding: 20px 16px;
    text-align: center;
    border: 1px solid #FFD9B5;
  }
  .hp-feature-icon {
    font-size: 36px;
    margin-bottom: 10px;
    display: block;
  }
  .hp-feature-card h3 {
    font-size: 14px;
    font-weight: 700;
    color: var(--orange);
    margin-bottom: 6px;
  }
  .hp-feature-card p {
    font-size: 12px;
    color: var(--text-sub);
    line-height: 1.6;
  }

  /* ======= ITEMS ======= */
  .hp-items-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
  }
  .hp-item-card {
    background: var(--white);
    border-radius: var(--radius);
    padding: 16px 12px;
    text-align: center;
    border: 1px solid #eee;
  }
  .hp-item-icon {
    font-size: 30px;
    display: block;
    margin-bottom: 8px;
  }
  .hp-item-card p {
    font-size: 12px;
    font-weight: 500;
    color: var(--text);
  }

  /* ======= FLOW ======= */
  .hp-flow {
    display: flex;
    flex-direction: column;
    gap: 0;
  }
  .hp-flow-step {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 0;
    border-bottom: 1px dashed #FFD9B5;
  }
  .hp-flow-step:last-child { border-bottom: none; }
  .hp-flow-num {
    width: 36px;
    height: 36px;
    min-width: 36px;
    background: var(--orange);
    color: var(--white);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 15px;
  }
  .hp-flow-content h3 {
    font-size: 15px;
    font-weight: 700;
    color: var(--text);
    margin-bottom: 4px;
  }
  .hp-flow-content p {
    font-size: 13px;
    color: var(--text-sub);
  }

  /* ======= AREA ======= */
  .hp-area-box {
    background: var(--white);
    border-radius: var(--radius);
    border: 2px solid var(--orange);
    padding: 20px;
  }
  .hp-area-box h3 {
    font-size: 16px;
    font-weight: 700;
    color: var(--orange);
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .hp-area-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
  .hp-area-tag {
    background: var(--orange-light);
    color: var(--orange-dark);
    border-radius: 20px;
    padding: 4px 14px;
    font-size: 13px;
    font-weight: 500;
  }
  .hp-area-note {
    margin-top: 12px;
    font-size: 12px;
    color: var(--text-sub);
    padding-left: 8px;
    border-left: 3px solid var(--orange);
  }

  /* ======= VOICE ======= */
  .hp-voices {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }
  .hp-voice-card {
    background: var(--white);
    border-radius: var(--radius);
    padding: 16px 20px;
    border-left: 4px solid var(--orange);
  }
  .hp-voice-stars {
    color: #FFC107;
    font-size: 14px;
    margin-bottom: 6px;
  }
  .hp-voice-text {
    font-size: 13px;
    color: var(--text);
    margin-bottom: 8px;
    line-height: 1.7;
  }
  .hp-voice-author {
    font-size: 12px;
    color: var(--text-sub);
    font-weight: 500;
  }

  /* ======= FAQ ======= */
  .hp-faq {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .hp-faq-item {
    background: var(--white);
    border-radius: var(--radius);
    overflow: hidden;
    border: 1px solid #FFD9B5;
  }
  .hp-faq-q {
    padding: 14px 16px;
    background: var(--orange-light);
    font-weight: 700;
    font-size: 14px;
    color: var(--orange-dark);
    display: flex;
    gap: 10px;
    align-items: flex-start;
  }
  .hp-faq-q-label {
    background: var(--orange);
    color: var(--white);
    border-radius: 4px;
    padding: 1px 8px;
    font-size: 12px;
    min-width: 22px;
    text-align: center;
  }
  .hp-faq-a {
    padding: 12px 16px;
    font-size: 13px;
    color: var(--text);
    display: flex;
    gap: 10px;
    align-items: flex-start;
  }
  .hp-faq-a-label {
    background: var(--green);
    color: var(--white);
    border-radius: 4px;
    padding: 1px 8px;
    font-size: 12px;
    min-width: 22px;
    text-align: center;
  }

  /* ======= CONTACT ======= */
  .hp-contact {
    background: var(--orange);
    padding: 36px 24px;
    text-align: center;
    color: var(--white);
  }
  .hp-contact h2 {
    font-family: 'M PLUS Rounded 1c', sans-serif;
    font-size: 22px;
    font-weight: 900;
    margin-bottom: 8px;
  }
  .hp-contact-tel {
    font-size: 36px;
    font-weight: 900;
    letter-spacing: 2px;
    margin: 12px 0;
  }
  .hp-contact-note {
    font-size: 13px;
    opacity: 0.9;
    margin-bottom: 20px;
  }

  /* ======= FOOTER ======= */
  .hp-footer {
    background: #333;
    color: #aaa;
    text-align: center;
    padding: 20px;
    font-size: 12px;
  }
  .hp-footer p { margin-bottom: 4px; }

  /* SECTION LABEL */
  .section-emoji {
    font-size: 20px;
    margin-right: 6px;
  }
</style>

<div class="hp-wrap">

  <!-- HEADER -->
  <header class="hp-header">
    <div class="hp-logo">
      <div class="hp-logo-icon">🚚</div>
      <div>
        <div class="hp-logo-text">ひなたリユース</div>
        <div class="hp-logo-sub">横浜エリア 出張買取・お庭のお手入れ</div>
      </div>
    </div>
    <div class="hp-header-tel">
      <div class="hp-tel-label">📞 お気軽にご相談ください</div>
      <div class="hp-tel-num">090-7807-6643</div>
    </div>
  </header>

  <!-- NAV -->
  <nav class="hp-nav">
    <a href="#">ホーム</a>
    <a href="#">買取品目</a>
    <a href="#">買取の流れ</a>
    <a href="#">対応エリア</a>
    <a href="#">お客様の声</a>
    <a href="#">よくある質問</a>
    <a href="#">お問い合わせ</a>
  </nav>

  <!-- HERO -->
  <section class="hp-hero">
    <div class="hp-hero-badge">🌟 横浜エリア対応 不用品買取 出張査定無料</div>
    <h1>横浜の不用品買取は<br><span>ひなたリユース</span>にお任せ！</h1>
    <p class="hp-hero-sub">お庭のお手入れも承ります ♪ 出張査定は完全無料・土日祝もOK！</p>
    <div class="hp-hero-points">
      <div class="hp-hero-point">✅ 出張査定無料</div>
      <div class="hp-hero-point">✅ 土日祝OK</div>
      <div class="hp-hero-point">✅ 1点からOK</div>
      <div class="hp-hero-point">✅ 即日対応可</div>
    </div>
    <div class="hp-cta-buttons">
      <button class="btn-orange">📞 今すぐ電話する</button>
      <button class="btn-line">💬 LINEで問い合わせ</button>
    </div>
  </section>

  <!-- FEATURES -->
  <section class="hp-section">
    <div class="hp-section-title">
      <h2><span>ひなたリユース</span>が選ばれる理由</h2>
      <p>お客様に安心してご利用いただける3つのポイント</p>
    </div>
    <div class="hp-features">
      <div class="hp-feature-card">
        <span class="hp-feature-icon">🆓</span>
        <h3>出張査定 完全無料</h3>
        <p>お見積もり・出張費・キャンセル料すべて無料。お気軽にご依頼ください。</p>
      </div>
      <div class="hp-feature-card">
        <span class="hp-feature-icon">📅</span>
        <h3>土日祝も対応</h3>
        <p>お仕事の方でも安心。土曜・日曜・祝日もご予約受付しております。</p>
      </div>
      <div class="hp-feature-card">
        <span class="hp-feature-icon">⚡</span>
        <h3>スピード対応</h3>
        <p>お問い合わせから最短即日訪問。お急ぎの場合もご相談ください。</p>
      </div>
    </div>
  </section>

  <!-- ITEMS -->
  <section class="hp-section hp-section-alt">
    <div class="hp-section-title">
      <h2>主な<span>買取品目</span></h2>
      <p>こんなものも買い取ります！まずはご相談ください</p>
    </div>
    <div class="hp-items-grid">
      <div class="hp-item-card"><span class="hp-item-icon">🪑</span><p>家具・インテリア</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">📺</span><p>家電製品</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">👜</span><p>ブランド品</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">⌚</span><p>時計・宝石</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">📷</span><p>カメラ・光学</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">🎸</span><p>楽器</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">🏌️</span><p>スポーツ用品</p></div>
      <div class="hp-item-card"><span class="hp-item-icon">📚</span><p>本・CD・DVD</p></div>
    </div>
    <p style="text-align:center;margin-top:16px;font-size:13px;color:#888;">※ 上記以外もお気軽にご相談ください。状態によっては買取できない場合があります。</p>
  </section>

  <!-- GARDEN -->
  <section class="hp-section">
    <div class="hp-section-title">
      <h2>🌿 <span>お庭のお手入れ</span>も承ります</h2>
      <p>草刈り・剪定・不用品の片付けをまとめてお任せください</p>
    </div>
    <div style="background:#E8F5E9;border-radius:12px;padding:20px;display:flex;gap:16px;align-items:center;border:1px solid #C8E6C9;">
      <div style="font-size:48px;">🌳</div>
      <div>
        <h3 style="font-size:15px;font-weight:700;color:#2E7D32;margin-bottom:8px;">庭の不用品回収と草刈りを同時に！</h3>
        <p style="font-size:13px;color:#388E3C;line-height:1.7;">庭木の剪定・草刈り・不要な植木鉢や農具の買取・処分まで、まとめてお任せいただけます。横浜エリアのお庭のことは何でもご相談ください。</p>
      </div>
    </div>
  </section>

  <!-- FLOW -->
  <section class="hp-section hp-section-alt">
    <div class="hp-section-title">
      <h2><span>買取の流れ</span></h2>
      <p>簡単4ステップで完了します</p>
    </div>
    <div class="hp-flow">
      <div class="hp-flow-step">
        <div class="hp-flow-num">1</div>
        <div class="hp-flow-content">
          <h3>📞 お問い合わせ</h3>
          <p>電話・LINE・メールフォームからお気軽にご連絡ください。買取希望品の内容と訪問日時を決定します。</p>
        </div>
      </div>
      <div class="hp-flow-step">
        <div class="hp-flow-num">2</div>
        <div class="hp-flow-content">
          <h3>🚚 ご訪問・出張査定</h3>
          <p>横浜エリアへ無料で伺います。丁寧に商品を確認し、その場で査定金額をお伝えします。</p>
        </div>
      </div>
      <div class="hp-flow-step">
        <div class="hp-flow-num">3</div>
        <div class="hp-flow-content">
          <h3>✅ 査定金額のご確認</h3>
          <p>査定金額にご納得いただけましたら買取成立です。もちろんキャンセルも無料です。</p>
        </div>
      </div>
      <div class="hp-flow-step">
        <div class="hp-flow-num">4</div>
        <div class="hp-flow-content">
          <h3>💴 その場でお支払い</h3>
          <p>買取金額を即時現金でお支払いします。面倒な手続き一切なし！</p>
        </div>
      </div>
    </div>
  </section>

  <!-- AREA -->
  <section class="hp-section">
    <div class="hp-section-title">
      <h2>📍 <span>対応エリア</span></h2>
      <p>横浜市を中心に神奈川県内に対応しております</p>
    </div>
    <div class="hp-area-box">
      <h3>🗺️ 主な対応エリア（横浜市）</h3>
      <div class="hp-area-tags">
        <span class="hp-area-tag">鶴見区</span>
        <span class="hp-area-tag">神奈川区</span>
        <span class="hp-area-tag">西区</span>
        <span class="hp-area-tag">中区</span>
        <span class="hp-area-tag">南区</span>
        <span class="hp-area-tag">港南区</span>
        <span class="hp-area-tag">保土ケ谷区</span>
        <span class="hp-area-tag">旭区</span>
        <span class="hp-area-tag">磯子区</span>
        <span class="hp-area-tag">金沢区</span>
        <span class="hp-area-tag">港北区</span>
        <span class="hp-area-tag">緑区</span>
        <span class="hp-area-tag">青葉区</span>
        <span class="hp-area-tag">都筑区</span>
        <span class="hp-area-tag">戸塚区</span>
        <span class="hp-area-tag">栄区</span>
        <span class="hp-area-tag">泉区</span>
        <span class="hp-area-tag">瀬谷区</span>
      </div>
      <p class="hp-area-note">※ 川崎市・横須賀市など近隣エリアもご相談ください。エリア外でもお気軽にお問い合わせを！</p>
    </div>
  </section>

  <!-- VOICE -->
  <section class="hp-section hp-section-alt">
    <div class="hp-section-title">
      <h2><span>お客様の声</span></h2>
      <p>実際にご利用いただいたお客様からの声をご紹介します</p>
    </div>
    <div class="hp-voices">
      <div class="hp-voice-card">
        <div class="hp-voice-stars">★★★★★</div>
        <p class="hp-voice-text">家の引越しで大量の不用品が出ましたが、土曜日に来ていただけて助かりました。査定もその場ですぐにしていただき、思ったより高く買い取っていただけました。</p>
        <div class="hp-voice-author">横浜市港北区 / 40代女性</div>
      </div>
      <div class="hp-voice-card">
        <div class="hp-voice-stars">★★★★★</div>
        <p class="hp-voice-text">LINEで問い合わせたらすぐに返信が来て、翌日には来ていただけました。対応が丁寧で、庭の不用品と家電をまとめて引き取ってもらえたのでとても楽でした。</p>
        <div class="hp-voice-author">横浜市青葉区 / 60代男性</div>
      </div>
      <div class="hp-voice-card">
        <div class="hp-voice-stars">★★★★☆</div>
        <p class="hp-voice-text">庭の草刈りと一緒に古い農具や植木鉢も引き取っていただきました。一度で全部片付いてすっきりしました。また何かあればお願いしたいです。</p>
        <div class="hp-voice-author">横浜市緑区 / 70代女性</div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section class="hp-section">
    <div class="hp-section-title">
      <h2>よくある<span>ご質問</span></h2>
    </div>
    <div class="hp-faq">
      <div class="hp-faq-item">
        <div class="hp-faq-q"><span class="hp-faq-q-label">Q</span>出張費・査定料はかかりますか？</div>
        <div class="hp-faq-a"><span class="hp-faq-a-label">A</span>出張費・査定料・キャンセル料はすべて無料です。お気軽にご依頼ください。</div>
      </div>
      <div class="hp-faq-item">
        <div class="hp-faq-q"><span class="hp-faq-q-label">Q</span>土日祝日でも対応してもらえますか？</div>
        <div class="hp-faq-a"><span class="hp-faq-a-label">A</span>はい、土曜・日曜・祝日も対応しております。お仕事の方もご安心ください。</div>
      </div>
      <div class="hp-faq-item">
        <div class="hp-faq-q"><span class="hp-faq-q-label">Q</span>1点だけでも買い取ってもらえますか？</div>
        <div class="hp-faq-a"><span class="hp-faq-a-label">A</span>はい、1点からでも喜んで対応いたします。まずはお問い合わせください。</div>
      </div>
      <div class="hp-faq-item">
        <div class="hp-faq-q"><span class="hp-faq-q-label">Q</span>横浜市以外でも対応してもらえますか？</div>
        <div class="hp-faq-a"><span class="hp-faq-a-label">A</span>川崎市や横須賀市など神奈川県内の近隣エリアもご相談ください。エリア外でもお気軽にお問い合わせを！</div>
      </div>
      <div class="hp-faq-item">
        <div class="hp-faq-q"><span class="hp-faq-q-label">Q</span>壊れているものでも買い取れますか？</div>
        <div class="hp-faq-a"><span class="hp-faq-a-label">A</span>状態によってはお買取りが難しい場合もございますが、まずはご相談ください。処分のお手伝いも承ります。</div>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section class="hp-contact">
    <h2>📞 まずはお気軽にご相談ください！</h2>
    <p style="font-size:13px;opacity:0.9;margin-bottom:8px;">出張査定無料・土日祝OK・横浜エリア対応</p>
    <div class="hp-contact-tel">090-7807-6643</div>
    <p class="hp-contact-note">担当：日向 広幸 ｜ 受付時間 9:00〜19:00（土日祝も受付）</p>
    <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap;">
      <button class="btn-line" style="font-size:14px;padding:12px 28px;">💬 LINEで問い合わせる</button>
      <button style="background:var(--white);color:var(--orange);border:none;border-radius:40px;font-size:14px;font-weight:700;padding:12px 28px;cursor:pointer;">📧 メールフォーム</button>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="hp-footer">
    <p style="font-size:14px;color:#ccc;font-weight:500;margin-bottom:8px;">ひなたリユース</p>
    <p>横浜エリア 出張買取・お庭のお手入れ</p>
    <p style="margin-top:4px;">Tel: 090-7807-6643 ｜ 担当：日向 広幸</p>
    <p style="margin-top:12px;">© 2024 ひなたリユース All rights reserved.</p>
  </footer>

</div>
</body></html>
