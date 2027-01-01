# SSGL

プログラミング初学者と、初学者をフォローするメンターに向けた学習支援サービスです。2020年に個人で開発しました。

初学者向けの学習サービスが充実している一方で、環境構築やバージョンの差異でつまずいたり、モチベーションを保てずに挫折する方が多いと感じていました。

そのため、メンターが1人ひとりに合ったタスクを出し、理解度やモチベーションを確認しながら、タスクを見直していけるサービスがあればよいのではないかと考えました。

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

Ruby on Railsで開発し、AWSのEC2で動かしていました。EC2はパブリックサブネットに、データベースのRDS（PostgreSQL）はプライベートサブネットに配置しています。

CircleCIでRuboCopとRSpecを実行し、デプロイにはCapistranoを使用しました。

コードは<a href="https://github.com/yodev21/ssgl" target="_blank" rel="noopener">GitHub</a>で公開しています。
