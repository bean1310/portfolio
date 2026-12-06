<script>
  import IntersectionObserver from "svelte-intersection-observer";

  import Block from "./lib/Block.svelte"

  let about_element;
  let home_element;
  let works_element;
  let is_about_in_viewpoint = false;
  let is_home_in_viewpoint = false;
  let is_works_in_viewpoint = false;
  let contentName = 'Home';

  $: if (is_about_in_viewpoint) {
    contentName = 'About'
  }

  $: if (is_home_in_viewpoint) {
    contentName = 'Home'
  }

  $: if (is_works_in_viewpoint) {
    contentName = 'Works'
  }
</script>

<main>
  <div class="banner">
    <p id="header">{contentName}</p>
  </div>
  <div id="contents">
  <IntersectionObserver element={home_element} bind:intersecting={is_home_in_viewpoint} rootMargin="-20% 0px">
    <div bind:this={home_element} class="page" id="home_page">
      <p><b>Welcome to my portfolio</b></p>
      <img src="img/top.jpeg" id="top_page_photo" />
      <p>白と黒が好きです．コンピュータの0と1と同じように．</p>
    </div>
  </IntersectionObserver>
  <hr>
  <IntersectionObserver element={about_element} bind:intersecting={is_about_in_viewpoint} rootMargin="-50% 0px">
    <div bind:this={about_element} class="about page">
      <Block title={"Basic Info"} content={
        "名前：松下 意悟<br> \
        所属：NTTドコモビジネス株式会社<br> \
        お仕事キーワード：OpenStack, IaaS, Virtualization"
      } />
      <Block
        title="Social Media"
        content='
          X：<a href="https://x.com/0x0000_051e" target="_blank" rel="noopener">@0x0000_051e</a><br>
          GitHub：<a href="https://github.com/bean1310" target="_blank" rel="noopener">MATSUSHITA Isato</a><br>
          読書メータ：<a href="https://bookmeter.com/users/653057" target="_blank" rel="noopener">BEAN</a><br>
          KeyBase：<a href="https://keybase.io/bean_comp" target="_blank" rel="noopener">BEAN</a>
        '
      />
      <Block
        title="Sites"
        content='
          技術ブログのつもり...：<a href="https://beanlog.xyz" target="_blank" rel="noopener">BEANLOG</a><br>
        '
      />
    </div>
  </IntersectionObserver>
  <hr>
  <IntersectionObserver element={works_element} bind:intersecting={is_works_in_viewpoint} rootMargin="-50% 0px">
    <div bind:this={works_element} name="works" class="page">
          <Block 
              title="RaspiMonitor"
              subTitle="Raspberry Piの状態を表示するWebアプリケーション"
              image='./img/works/raspiMonitor.png'
              content='<p>
                  <a href="https://github.com/bean1310/RaspiMonitor" target="_blank" rel="noopener">GitHub</a><br>
                  PHP, Laravel, jQuery, Vue.js
              </p>
              '
              boxWidth='40%'
          />
          <Block
              title="SnakeGame"
              subTitle="ヘビのあのゲーム"
              image='./img/works/snakeGame.png'
              content='
                  <p>
                      <a href="https://github.com/bean1310/snakeGame" target="_blank" rel="noopener">GitHub</a><br>
                      C, ncurses
                  </p>
              '
              boxWidth='40%'

          />
          <Block
              title="Portfolio"
              subTitle="このページ"
              image='./img/works/portfolio.png'
              content='
                  <p>
                      <a href="https://github.com/bean1310/portfolio" target="_blank" rel="noopener">GitHub</a><br>
                      JavaScript, Svelte, Sass(SCSS)
                  </p>
              '
              boxWidth='40%'

          />
          <Block
              title="Others"
              content='
                  <p>他にもオープンソースでないものいろいろやってます．</p>
                  <ul>
                      <li>NFCカードを利用した蔵書管理WPFアプリ</li>
                      <li><a href="https://github.com/bean1310/2048-java-practice" target="_blank" rel="noopener">Javaによる2048的ゲーム</a></li>
                      <li>Rpi用の赤外線を簡単に送信/受信するソフトウェア: <a href="https://github.com/bean1310/sendIR-RPi">sendIR-RPi</a> / <a href="https://github.com/bean1310/readIR-RPi">readIR-RPi</a>
                      <li>Minecraft PE Script Mod : <a href="http://zns5.web.fc2.com/obs_ja.html" target="_blank" rel="noopener">Obs+ Mod</a></li>
                      <li>Minecraft PE Script Mod : <a href="http://zns5.web.fc2.com/shs_ja.html" target="_blank" rel="noopener">Steve_h8s_snow</a></li>
                  </ul>
              '
              boxWidth='40%'

          />
          <Block
            title="Contributions"
            content='
            <p>翻訳協力・寄稿・載ったもの</p>
            <ul>
                <li><a href="https://openinfra.org/digital-sovereignty-jp/" target="_blank" rel="noopener">OpenInfra デジタル主権ガイド</a>の日本語版の翻訳（<a href="https://openinfra.org/blog/openinfra-digital-sovereignty-guides-in-japanese" target="_blank" rel="noopener">関連するOpenInfraのBlog記事</a>）</li>
                <li><a href="https://note.nttdocomo-fresh.jp/n/ndd6313f45f6c" target="_blank" rel="noopener">【社員紹介#14】たくさんのコンピュータのお世話をするおしごと（クラウド開発エンジニア）<a/></li>
                <li><a href="https://engineers.ntt.com/entry/2022/12/06/081251" target="_blank" rel="noopener">uefi-rsを使わずにRustでMikanOSをやっていく話<a/></li>
                <li><a href="https://engineers.ntt.com/entry/2023/01/24/102834" target="_blank" rel="noopener">NTT Comのエンジニアコミュニティイベント【Tech-Night/Tech-Midnight】<a/></li>
                <li><a href="https://engineers.ntt.com/entry/202509-tech-night-irl/entry" target="_blank" rel="noopener">生成 AI からセキュリティまで！数年ぶりのオフライン開催 Tech-Night イベントレポート<a/></li>
            </ul>
            '
            boxWidth="40%"
          />
          <Block
              title="Research"
              content='
                  <p>研究に関しては現在3件の研究会発表があります．</p>
                  <ul>
                      <li><a href="http://id.nii.ac.jp/1001/00203880" target="_blank" rel="noopener">IoTの安全性向上のためのOSセキュリティ機能調査<a/></li>
                      <li><a href="http://id.nii.ac.jp/1001/00209628" target="_blank" rel="noopener">IoT 機器向けアプリケーション隔離実行基盤の検討<a/></li>
                      <li><a href="http://id.nii.ac.jp/1001/00217220" target="_blank" rel="noopener">Cortex-M用TrustZoneを用いたIoT機器向けタスク隔離実行基盤の設計<a/></li>
                  </ul>
              '
              boxWidth='40%'

          />
    </div>
  </IntersectionObserver>
</main>
