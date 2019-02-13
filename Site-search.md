The site is using the component https://octobercms.com/plugin/offline-sitesearch currently although there are plans to use a different engine (Algolia) for the site search.

Main site search page /search
Search results page /search-results

Module on the top nav

<div class="d-flex order-lg-4 ml-auto">
<form class="input-icon my-lg-0 d-none d-md-block" action="{{ 'search-results' | page }}" method="get">
<input name="q" type="text" class="form-control header-search" placeholder="Search&hellip;" autocomplete="on" tabindex="1">
<div class="input-icon-addon">
<i class="fe fe-search"></i>
</div>
</form>

Indexes blog content by default. CMS content pages need some extra work to index https://github.com/OFFLINE-GmbH/oc-site-search-plugin#cms-pages-experimental