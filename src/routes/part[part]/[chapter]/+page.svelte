<script>
  import { chapterPath, partPath } from '$lib/content.js';
  import { withBase } from '$lib/html.js';
  import quizMap from '$lib/quiz-map.json';

  let { data } = $props();

  const { part, chapter, content, prev, next } = $derived(data);

  // the quiz container is part of the app, so hydration cannot drop it
  const quizFile = $derived.by(() => {
    const file = quizMap.quizzes?.[`/part${part.part}/${chapter.slug}/`];
    return file ? '../../quiz/' + file : null;
  });

  let activeId = $state('');

  /** @type {{ id: string, text: string, depth: number }[]} */
  const headings = $derived(content?.headings || []);

  $effect(() => {
    if (!headings.length) return;
    const elements = headings
      .map((h) => document.getElementById(h.id))
      .filter((el) => el !== null);

    const onScroll = () => {
      let current = elements[0]?.id || '';
      for (const el of elements) {
        if (el.getBoundingClientRect().top <= 120) {
          current = el.id;
        }
      }
      activeId = current;
    };

    onScroll();
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<svelte:head>
  <title>{chapter.title} - الجزء {part.part} | Full Stack open</title>
  <meta name="description" content={part.description} />
</svelte:head>

<div class="container">
  <div class="chapter-layout">
    <aside class="toc">
      <p class="toc__title">في هذه الصفحة</p>
      <ul>
        {#each headings as heading}
          <li class:toc__depth-3={heading.depth === 3}>
            <a
              href={`#${heading.id}`}
              class:active={activeId === heading.id}>{heading.text}</a
            >
          </li>
        {/each}
      </ul>
    </aside>

    <article>
      <div class="chapter-banner" style={`background:${part.color}`}></div>

      <div class="chapter-header">
        <p class="chapter-header__part">
          <a href={partPath(part.part)}>الجزء {part.part}: {part.title}</a>
        </p>
        <h1>{chapter.title}</h1>
      </div>

      <div class="course-content">
        {@html withBase(content?.html) || ''}
      </div>

      {#if quizFile}
        <div class="aq-embed" data-quiz={quizFile}></div>
      {/if}

      <div class="prev-next">
        {#if prev}
          <a class="prev" href={chapterPath(prev.part, prev.chapter)}>
            <span class="prev-next__label">الفصل السابق</span>
            <span class="prev-next__title">{prev.chapter.title}</span>
          </a>
        {:else}
          <a class="prev" href={partPath(part.part)}>
            <span class="prev-next__label">العودة</span>
            <span class="prev-next__title">فصول الجزء {part.part}</span>
          </a>
        {/if}
        {#if next}
          <a class="next" href={chapterPath(next.part, next.chapter)}>
            <span class="prev-next__label">الفصل التالي</span>
            <span class="prev-next__title">{next.chapter.title}</span>
          </a>
        {/if}
      </div>
    </article>
  </div>
</div>
