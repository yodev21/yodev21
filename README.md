<div class="github-profile-intro">
  <h1>田中遥介</h1>
  <p>Webサービス開発のテックリードを担当しています。設計、実装、クラウドの構築から、リリース後の運用・改善まで携わっています。</p>
  <p>2021年に開発エンジニアとして転職し、Ruby on Rails、Python、Goを使ったアプリ開発と、AWS、Azure、Google Cloudの構築・運用を経験しました。直近ではAIエージェントのPoCにも参加しています。</p>
  <p><a href="README.en.md">English</a> · <a href="https://yodev21.github.io/yodev21/">プロフィールサイト</a></p>
</div>

<h2 id="works">作ったもの</h2>

<h3><a href="https://kikusyo.com/" target="_blank" rel="noopener">聴くっしょ！</a></h3>

小説と朗読の投稿サイトです。作家が投稿した小説に声優・ナレーターが朗読を申請し、許可を得た作品をYouTubeなどで公開できます。

<dl class="spec">
  <div><dt>期間</dt><dd>2022年4月〜</dd></div>
  <div><dt>体制</dt><dd>2名（企画・開発・インフラを担当）</dd></div>
  <div><dt>技術</dt><dd>Go / Next.js / PostgreSQL / Google Cloud / Cloudflare / Terraform</dd></div>
  <div><dt>規模</dt><dd>小説 約640作品、朗読 約430作品</dd></div>
</dl>

<div class="shots">
  <figure>
    <img src="assets/images/projects/kikusyo-top.webp" alt="聴くっしょ！のトップページ" width="1200" height="420" loading="lazy">
    <figcaption>トップページ</figcaption>
  </figure>
  <figure>
    <img src="assets/images/projects/kikusyo-recitation.webp" alt="朗読の再生画面。左に動画、右に小説の本文が並んでいる" width="1200" height="750" loading="lazy">
    <figcaption>朗読の再生画面（作品は表示例）</figcaption>
  </figure>
</div>

2026年に、Ruby on RailsとAWSの構成からGo、Next.js、Google Cloudへ移行しました。

<figure class="architecture-diagram">
  <img src="assets/images/architecture/runtime.svg" alt="Cloudflareを入口に、Cloud Run上のNext.jsとGo APIからCloud SQL、Cloud Storage、Secret Managerなどへ接続するGoogle Cloudの構成図" loading="lazy">
  <figcaption>現在の構成</figcaption>
</figure>

<div class="entry">
<a class="entry__image" href="projects/personal/02_小説朗読投稿サービス_移行.html" tabindex="-1" aria-hidden="true"><img src="assets/images/architecture/delivery.svg" alt="" loading="lazy"></a>

<h4><a href="projects/personal/02_小説朗読投稿サービス_移行.html">RailsからGoとNext.jsへの移行</a></h4>

<p class="entry__tech">Cloud Run / Cloud SQL / Terraform / GitHub Actions</p>
</div>

<div class="entry">
<a class="entry__image" href="projects/personal/03_小説朗読投稿サービス_セキュリティ.html" tabindex="-1" aria-hidden="true"><img src="assets/images/architecture/security.svg" alt="" loading="lazy"></a>

<h4><a href="projects/personal/03_小説朗読投稿サービス_セキュリティ.html">セキュリティ対策</a></h4>

<p class="entry__tech">Cloudflare WAF / distroless / Trivy / BigQuery</p>
</div>

<div class="entry">
<a class="entry__image" href="projects/personal/01_小説朗読投稿サービス.html" tabindex="-1" aria-hidden="true"><img src="assets/images/architecture/before.svg" alt="" loading="lazy"></a>

<h4><a href="projects/personal/01_小説朗読投稿サービス.html">Railsで動かしていた頃の構成</a></h4>

<p class="entry__tech">Lightsail / EC2 / Lambda / CloudWatch</p>
</div>

<h3>SSGL</h3>

プログラミング初学者とメンター向けの学習支援サービスです。メンターが1人ひとりに合ったタスクを作成し、理解度とモチベーションを確認しながら見直していきます。

<dl class="spec">
  <div><dt>期間</dt><dd>2020年</dd></div>
  <div><dt>体制</dt><dd>個人開発</dd></div>
  <div><dt>技術</dt><dd>Ruby on Rails / PostgreSQL / AWS / CircleCI</dd></div>
  <div><dt>受賞</dt><dd>プログラミングスクール卒業生のコンテスト「editch」審査員賞</dd></div>
</dl>

<div class="entry">
<a class="entry__image" href="projects/personal/00_SSGL.html" tabindex="-1" aria-hidden="true"><img src="assets/images/architecture/ssgl.svg" alt="" loading="lazy"></a>

<h4><a href="projects/personal/00_SSGL.html">SSGLの機能と構成</a></h4>

<p class="entry__tech">Ruby on Rails / EC2 / RDS / CircleCI / Capistrano</p>
</div>

<h2 id="interviews">インタビュー</h2>

- <a href="https://careers.lt-s.jp/students/interview/newgrad-bp-001002-1-1-0-0" target="_blank" rel="noopener">「遠くにいくなら皆で」チーム志向で進むエンジニアの道</a>
- <a href="https://clover.lt-s.jp/9295" target="_blank" rel="noopener">上流から実装・運用まで LTSのAWS構築・アプリ開発</a>
- <a href="https://good-companies.jp/2024/07/12/lt-s/" target="_blank" rel="noopener">働く豊かさや楽しさを仲間と分かち合える環境</a>
- <a href="https://note.com/d_biz_share/n/n07cc2eac3b22" target="_blank" rel="noopener">editchインタビュー #1</a>
