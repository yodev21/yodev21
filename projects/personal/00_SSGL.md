# SSGL

プログラミング初学者と、初学者をフォローするメンター向けの学習支援サービスです。サービス名は「Small Step is a Giant Leap」の略です。2020年に個人で開発し、プログラミングスクール卒業生のコンテスト<a href="https://note.com/d_biz_share/n/n07cc2eac3b22" target="_blank" rel="noopener">editch</a>で審査員賞をいただきました。

初学者向けの学習サービスが整っている中でも、環境構築やバージョンの差異で挫折する方が多いと感じていました。学習環境や習得度にも個人差があります。

そのため、メンターが1人ひとりに合ったタスクを作成し、理解度とモチベーションを確認しながら見直していけるサービスを開発しました。

## 機能

- チームの作成と、メンターの任命
- タスクの作成と提出
- コメントを使ったレビューと差し戻し
- タスクの難易度やモチベーションのフィードバック

## 構成

<figure class="architecture-diagram">
  <img src="../../assets/images/architecture/ssgl.svg" alt="SSGLの構成図。Route 53とELBを経由してパブリックサブネットのEC2で動くNginxとRailsに接続し、データベースはプライベートサブネットのRDS、画像はS3を使用している。CircleCIとCapistranoを使ってデプロイする" loading="lazy">
  <figcaption>AWSの構成とデプロイの流れ</figcaption>
</figure>

Ruby on Railsで開発し、AWSのEC2で運用していました。EC2はパブリックサブネット、RDS（PostgreSQL）はプライベートサブネットに配置しています。

CircleCIでRuboCopとRSpecを実行し、Capistranoでデプロイしています。

ソースコードは<a href="https://github.com/yodev21/ssgl" target="_blank" rel="noopener">GitHub</a>で公開しています。
