<div class="github-profile-intro">
  <h1>田中遥介 — Tech Lead</h1>
  <p>要求整理から設計、開発、運用までを担うテックリードです。規模やコスト、実際の使われ方を見て、構成と進め方を選び直します。</p>
  <p><a href="README.en.md">English</a> · <a href="https://yodev21.github.io/yodev21/">プロフィールサイト</a></p>
</div>

<h2 id="about">プロフィール</h2>

テックリードとして、要求がまだ固まっていない段階から関係者と対話し、設計・実装・運用までつなげています。クラウド基盤だけ、アプリケーションだけに分けず、プロダクト全体を見ながら必要なところに手を動かすスタイルです。

個人では、小説・朗読投稿サービスを企画・開発し、2022年から運営しています。長く使われるサービスを自分で運用する中で、機能開発だけでなく、障害対応、コスト、分析、継続的な改善まで経験してきました。

## 仕事で大切にしていること

<div class="capability-grid">
  <section>
    <span class="section-number">01</span>
    <h3>要求を構造化する</h3>
    <p>コンサルタントや利用者との対話、プロトタイプを通じて曖昧な要求を整理し、実装可能な単位へ分解します。</p>
  </section>
  <section>
    <span class="section-number">02</span>
    <h3>プロダクトまでつなぐ</h3>
    <p>クラウド設計・構築からアプリケーション実装、本番適用までを横断し、判断とデリバリーを前に進めます。</p>
  </section>
  <section>
    <span class="section-number">03</span>
    <h3>チームの速度を上げる</h3>
    <p>AIを使った実装とレビュー、分析・可観測性、開発基盤を整え、職種や経験を問わず力を発揮できる進め方を設計します。</p>
  </section>
</div>

<h2 id="current-technologies">今扱っている技術</h2>

| 領域 | 主な技術・テーマ |
|---|---|
| **AI × プロダクト** | Vertex AI / Amazon Bedrock / Azure OpenAI / AIエージェント |
| **Cloud Native** | Google Cloud / AWS / Azure / Cloudflare |
| **Application** | Go / Python / TypeScript / Next.js |
| **Platform & Delivery** | Terraform / Docker / GitHub Actions / Observability |

[これまでに使用した技術をすべて見る →](TECHNOLOGIES.md)

<h2 id="selected-work">主な実績</h2>

<div class="selected-work-list">
  <h3>AIエージェントとWebサービスの開発</h3>
  <p><strong>Tech Lead · AWS / Azure / Google Cloud / Terraform / Python / Go / Next.js</strong></p>
  <p>仕事では、AIエージェントのPoCとWebサービスの立ち上げでテックリードをしています。要件の整理から実装まで担当し、Webサービスでは運用体制づくりも受け持っています。これまでにSaaSの基盤、データ分析基盤、AI検索のPoCにも携わりました。</p>
  <h3>小説・朗読投稿サービスのリアーキテクチャ</h3>
  <p><strong>個人開発 · Go / Next.js / Google Cloud / Terraform</strong></p>
  <p>一時的に月間約14,000PVを記録したRailsサービスを、4年間の運用経験をもとに再設計。AIを活用した開発・品質管理と、分析・可観測性を含む運用基盤へ移行し、現在も運営しています。</p>
  <h3>小説・朗読投稿サービスのセキュリティ</h3>
  <p><strong>個人開発 · Cloudflare / distroless / Trivy / BigQuery</strong></p>
  <p>AIで攻撃も速くなることを前提に、構築時から攻撃を想定したテスト、脆弱性検査、distrolessコンテナ、鍵を置かないデプロイを組み込みました。運用後はアクセスログを定期的に確認し、WAF、認証、権限を段階的に強化しています。</p>
</div>

[セキュリティの取り組みを見る →](projects/personal/03_小説朗読投稿サービス_セキュリティ.md)

[個人開発の詳細を見る →](projects/personal/)

## チームでの進め方

### 遠くにいくなら、皆で

技術選定だけでなく、判断の背景を共有し、チームが自律的に動ける状態をつくることを重視しています。自ら実装しながら、デザイナーやエンジニアと一緒に進め、要求・設計・運用の間にある認識差を埋めます。

AIは実装や調査に使いますが、出力をそのまま採用することはしません。目的に合っているかを判断し、コード、テスト、セキュリティ、運用まで確認するところを自分の役割と考えています。

## 資格・発信

### 資格

- Registered Product Owner — Scrum Inc.（2026）
- AWS Certified Solutions Architect – Associate
- AWS Certified Developer – Associate
- JDLA Deep Learning for GENERAL

### インタビュー・記事

<div class="article-grid">
  <a class="article-card" href="https://careers.lt-s.jp/students/interview/newgrad-bp-001002-1-1-0-0" target="_blank" rel="noopener">
    <div class="article-card__media" aria-hidden="true"><img src="assets/images/articles/team-interview.svg" alt="" width="360" height="219" loading="lazy"></div>
    <div class="article-card__body"><p class="article-card__source">careers.lt-s.jp</p><h4 class="article-card__title">「遠くにいくなら皆で」チーム志向で進むエンジニアの道</h4><p>学び続ける姿勢と、メンバーの成長を支えるチームづくりについて話しました。</p></div>
  </a>
  <a class="article-card" href="https://clover.lt-s.jp/9295" target="_blank" rel="noopener">
    <div class="article-card__media" aria-hidden="true"><img src="assets/images/articles/cloud-interview.svg" alt="" width="360" height="219" loading="lazy"></div>
    <div class="article-card__body"><p class="article-card__source">clover.lt-s.jp</p><h4 class="article-card__title">上流から実装・運用まで LTSのAWS構築・アプリ開発</h4><p>AWS案件における上流工程から設計・実装・運用までの取り組みを紹介しています。</p></div>
  </a>
  <a class="article-card" href="https://good-companies.jp/2024/07/12/lt-s/" target="_blank" rel="noopener">
    <div class="article-card__media" aria-hidden="true"><img src="assets/images/articles/workplace-interview.svg" alt="" width="360" height="219" loading="lazy"></div>
    <div class="article-card__body"><p class="article-card__source">good-companies.jp</p><h4 class="article-card__title">働く豊かさや楽しさを仲間と分かち合える環境</h4><p>LTSでの働き方、キャリア、仲間と成長する環境についてのインタビューです。</p></div>
  </a>
  <a class="article-card" href="https://note.com/d_biz_share/n/n07cc2eac3b22" target="_blank" rel="noopener">
    <div class="article-card__media" aria-hidden="true"><img src="assets/images/articles/portfolio-interview.svg" alt="" width="360" height="219" loading="lazy"></div>
    <div class="article-card__body"><p class="article-card__source">note.com</p><h4 class="article-card__title">editchインタビュー #1</h4><p>ポートフォリオコンテストに参加した当時の経験と、その前後の変化を振り返っています。</p></div>
  </a>
</div>
