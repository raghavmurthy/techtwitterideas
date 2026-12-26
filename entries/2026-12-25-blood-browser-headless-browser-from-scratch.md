# Blood Browser: a 26 MB headless browser written from scratch in Blood, with no Chromium

**X post:** https://x.com/mynameisyahia/status/2136600291478798415  
**Author:** Yahia Bakour (@mynameisyahia), founder and CEO of a company whose bio describes one API to scrape, enrich and understand the web, per the X bio · posted 2026-12-25 (UTC) · 7,175 likes, 364 replies  
**Source:** the post, the attached video, the author's replies, and the Blood Browser README (https://github.com/context-dot-dev/blood-browser)

## What it is
Yahia Bakour announces a browser built from scratch in a language called Blood. The post lists a 26 MB size, no Chromium, screenshot support, a custom JavaScript engine, and compatibility with Playwright, Puppeteer and Selenium. It says the project is fully open source under the MIT licence. Against lightweight headless Chromium, the post claims about 4x faster runs, 97% less memory and 94% less CPU time.

The video presents the same product as Blood Browser, contrasts it with Chromium, and shows a crawl comparison: 3.8 seconds for Blood Browser versus 14.5 seconds for headless Chrome on the same crawl of 933 pages, labelled 3.8x faster against chrome-headless-shell 151. It also shows a command-line call that asks the browser for a page's HTML.

The repository README describes Blood Browser as a whole browser in one 26 MB file, built for scraping and automation, written in Blood, with no Chromium inside. It is aimed at scraping finished HTML, text, links or JSON after JavaScript has run; browser automation that can keep existing Playwright, Puppeteer or Selenium scripts; crawling at scale; screenshots and PDFs; and AI agents, through a built-in MCP server. The README's benchmark table compares it with chrome-headless-shell 151: 29 MB versus 1,011 MB of memory on a 933-page crawl, 3.8 seconds versus 14.5 seconds, and 1.3 seconds versus 21.2 seconds of CPU time. It also reports smaller gaps on other tasks, and says the gap is biggest on light pages, shrinks on heavy sites, and that Chrome wins some of those. Platforms listed are Linux, macOS and Windows.

In replies, the author says the language is called Blood and thanks kitlangton for making it. He says the work took over 6,000 commits before it was ported to a fresh repository, later says that fresh repository had 272 commits since the previous day, and describes the release as a pre-alpha. He says it is meant for agents and infrastructure rather than as a person's everyday browser, and that he runs a web scraping company with a large fleet of browsers.

Replies ask how compatible it is with existing Playwright suites and how the custom JavaScript engine holds up on heavy React sites. One reply says a personal benchmark confirmed it was fast. Others question maintenance, cost of the build, and whether complex sites work well.

## Thread highlights
> **@mynameisyahia:** We built a browser from scratch in blood.

> **@mynameisyahia:** The language it's built in is called blood

> **@mynameisyahia:** Btw this took me over 6000 commits before porting to the fresh repo

> **@mynameisyahia:** It's not meant for you, meant for the clankers

> **@hzt889:** How much of an existing Playwright test suite can you run unchanged?

## Implications
- **Agent workflows:** a small headless browser with an MCP server and Playwright, Puppeteer and Selenium compatibility is aimed at agents that scrape or drive pages, where memory per browser limits how many can run at once.
- **General 3D and game dev:** lighter page capture could help agents collect reference pages or screenshots, but the README says heavy sites narrow the advantage, so a game site with a large WebGL page is not the benchmark case.
- **Blender/Unity:** not discussed. A browser used to fetch docs or references is separate from the editor or engine runtime.
- **Model compression:** not discussed. The size claim is about the browser binary, not a model.
- **Experiment:** run the same small crawl once with Blood Browser and once with headless Chromium, and compare wall time, memory and whether the extracted HTML matches on both light pages and one heavy site.

## Tags
`browser` `scraping` `agents` `mcp` `open-source` `performance` `automation` `cli` `agent-tooling`
