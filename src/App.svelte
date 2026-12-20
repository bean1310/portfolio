<script>
  import IntersectionObserver from "svelte-intersection-observer";

  import Block from "./lib/Block.svelte";
  import { siteLabels, siteCopy } from "./lib/copy.js";

  const languageKey = 'portfolio.language';

  function preferredLanguage() {
    try {
      return localStorage.getItem(languageKey) === 'en' ? 'en' : 'ja';
    } catch {
      return 'ja';
    }
  }

  let language = preferredLanguage();
  $: labels = siteLabels[language];
  $: copy = siteCopy[language];
  $: document.documentElement.lang = language;

  function setLanguage(next) {
    language = next;
    try {
      localStorage.setItem(languageKey, next);
    } catch {
      // Switching still works when storage is unavailable.
    }
  }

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
    <div class="language-toggle" role="group" aria-label={language === 'ja' ? '表示言語' : 'Display language'}>
      <button type="button" lang="ja" aria-label="日本語" aria-pressed={language === 'ja'} onclick={() => setLanguage('ja')}><span aria-hidden="true">JA</span></button>
      <button type="button" lang="en" aria-label="English" aria-pressed={language === 'en'} onclick={() => setLanguage('en')}><span aria-hidden="true">EN</span></button>
    </div>
  </div>
  <div id="contents">
  <IntersectionObserver element={home_element} bind:intersecting={is_home_in_viewpoint} rootMargin="-20% 0px">
    <div bind:this={home_element} class="page" id="home_page">
      <p><b>{labels.welcome}</b></p>
      <img src="img/top.jpeg" alt="" id="top_page_photo" />
      <p>{labels.tagline}</p>
    </div>
  </IntersectionObserver>
  <hr>
  <IntersectionObserver element={about_element} bind:intersecting={is_about_in_viewpoint} rootMargin="-50% 0px">
    <div bind:this={about_element} class="about page">
      <Block title={labels.basicInfo} content={copy.basicInfo} />
      <Block
        title={labels.socialMedia}
        content={copy.socialMedia}
      />
      <Block
        title={labels.sites}
        content={copy.sites}
      />
    </div>
  </IntersectionObserver>
  <hr>
  <IntersectionObserver element={works_element} bind:intersecting={is_works_in_viewpoint} rootMargin="-50% 0px">
    <div bind:this={works_element} name="works" class="page">
          <Block
              title="RaspiMonitor"
              subTitle={labels.raspiMonitor}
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
              subTitle={labels.snakeGame}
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
              subTitle={labels.portfolio}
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
              title={labels.others}
              content={copy.others}
              boxWidth='40%'

          />
          <Block
            title={labels.contributions}
            content={copy.contributions}
            boxWidth="40%"
          />
          <Block
              title={labels.research}
              content={copy.research}
              boxWidth='40%'

          />
    </div>
  </IntersectionObserver>
  </div>
</main>
