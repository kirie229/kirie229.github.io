---
layout: page
title: Search
permalink: /search/
---

<input type="text" id="search-input" class="search-input" placeholder="输入关键词搜文章…">
<ul id="results-container" class="post-list"></ul>

<script src="https://cdn.jsdelivr.net/npm/simple-jekyll-search@1.10.0/dest/simple-jekyll-search.min.js"></script>
<script>
SimpleJekyllSearch({
  searchInput: document.getElementById('search-input'),
  resultsContainer: document.getElementById('results-container'),
  json: '{{ "/search.json" | relative_url }}',
  searchResultTemplate: '<li><span class="post-meta">{date}</span><h3><a class="post-link" href="{url}">{title}</a></h3><span class="post-arrow">↗</span></li>',
  noResultsText: '没有找到相关文章。',
  limit: 20,
  fuzzy: false
});
</script>
