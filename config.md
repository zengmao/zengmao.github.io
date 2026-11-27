<!--
Add here global page variables to use throughout your website.
-->
+++
author = "Mao Zeng"
mintoclevel = 2

ignore = ["_sass/", "Project.toml", "Manifest.toml"]
generate_rss = false
website_title = "Mao Zeng, University of Edinburgh"
website_descr = "Mao Zeng - Theoretical Physics, University of Edinburgh"
website_url = get(ENV, "PAGES_URL", "https://zengmao.github.io/")
prepath = String(strip(replace(website_url, r"^https?://[^/]+" => ""), '/'))
+++

<!--
Add here global latex commands to use throughout your pages.
-->
<!-- \newcommand{\R}{\mathbb R}
\newcommand{\scal}[1]{\langle #1 \rangle} -->
