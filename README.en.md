<div class="github-profile-intro">
  <h1>Yosuke Tanaka</h1>
  <p>Tech lead for web service development. My work covers design, implementation, cloud infrastructure, and operation and improvement after release.</p>
  <p>I moved into software development in 2021. Since then I have built applications with Ruby on Rails, Python and Go, and built and operated infrastructure on AWS, Azure and Google Cloud. I am currently also taking part in an AI agent PoC.</p>
  <p><a href="README.md">日本語</a> · <a href="https://yodev21.github.io/yodev21/README.en.html">Profile website</a></p>
</div>

<h2 id="works">Things I have built</h2>

<h3><a href="https://kikusyo.com/" target="_blank" rel="noopener">Kikusyo</a></h3>

A site for novels and readings. Voice actors and narrators request permission to read a novel, and can publish the approved work on YouTube and elsewhere.

<div class="shots">
  <figure>
    <img src="assets/images/projects/kikusyo-top.webp" alt="The Kikusyo top page" width="1200" height="420" loading="lazy">
    <figcaption>Top page</figcaption>
  </figure>
  <figure>
    <img src="assets/images/projects/kikusyo-recitation.webp" alt="A reading, with the video on the left and the text of the novel on the right" width="1200" height="750" loading="lazy">
    <figcaption>Reading page (sample work)</figcaption>
  </figure>
</div>

<dl class="spec">
  <div><dt>Period</dt><dd>April 2022 –</dd></div>
  <div><dt>Team</dt><dd>2 people (planning, development and infrastructure)</dd></div>
  <div><dt>Stack</dt><dd>Go / Next.js / PostgreSQL / Google Cloud / Cloudflare / Terraform</dd></div>
  <div><dt>Content</dt><dd>About 640 novels and 430 readings</dd></div>
</dl>

Migrated in 2026 from Ruby on Rails and AWS to Go, Next.js and Google Cloud.

<figure class="architecture-diagram">
  <img src="assets/images/architecture/runtime.svg" alt="Architecture diagram: Cloudflare in front of Next.js and a Go API on Cloud Run, connected to Cloud SQL, Cloud Storage and Secret Manager" loading="lazy">
  <figcaption>Current architecture</figcaption>
</figure>

The pages below are in Japanese.

<ul class="links">
  <li><a href="projects/personal/02_小説朗読投稿サービス_移行.html">Moving from Rails to Go and Next.js</a><span>Cloud Run / Cloud SQL / Terraform / GitHub Actions</span></li>
  <li><a href="projects/personal/03_小説朗読投稿サービス_セキュリティ.html">Security</a><span>Cloudflare WAF / distroless / Trivy / BigQuery</span></li>
  <li><a href="projects/personal/01_小説朗読投稿サービス.html">Previous architecture on Rails</a><span>Lightsail / EC2 / Lambda / CloudWatch</span></li>
</ul>

<h3>SSGL</h3>

A learning support service for programming beginners and their mentors. Mentors create tasks for each person and revise them based on understanding and motivation.

<dl class="spec">
  <div><dt>Period</dt><dd>2020</dd></div>
  <div><dt>Team</dt><dd>Personal project</dd></div>
  <div><dt>Stack</dt><dd>Ruby on Rails / PostgreSQL / AWS / CircleCI</dd></div>
  <div><dt>Award</dt><dd>Judge’s award at editch, a contest for programming school graduates</dd></div>
</dl>

<figure class="architecture-diagram">
  <img src="assets/images/architecture/ssgl.svg" alt="SSGL architecture: Route 53, ELB, EC2 in a public subnet and RDS in a private subnet" loading="lazy">
  <figcaption>Architecture in 2020</figcaption>
</figure>

<ul class="links">
  <li><a href="projects/personal/00_SSGL.html">Features and architecture of SSGL</a><span>Ruby on Rails / EC2 / RDS / CircleCI / Capistrano</span></li>
</ul>

<h2 id="interviews">Interviews (Japanese)</h2>

- <a href="https://careers.lt-s.jp/students/interview/newgrad-bp-001002-1-1-0-0" target="_blank" rel="noopener">“If you want to go far, go together” — a team-oriented engineering path</a>
- <a href="https://clover.lt-s.jp/9295" target="_blank" rel="noopener">From discovery to delivery — AWS and application development at LTS</a>
- <a href="https://good-companies.jp/2024/07/12/lt-s/" target="_blank" rel="noopener">Sharing a richer and more enjoyable working life at LTS</a>
- <a href="https://note.com/d_biz_share/n/n07cc2eac3b22" target="_blank" rel="noopener">editch interview #1</a>
