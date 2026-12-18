---
title: Publications
type: landing
cms_exclude: true
aliases:
  - /publications.html

sections:
  - block: markdown
    content:
      title: Publications
      text: |-
        My full publication list is also on [Google Scholar](https://scholar.google.com/citations?user=mjpqmUsAAAAJ).
        Jump to: [journal articles](#journal-articles) · [book chapters](#book-chapters) · [conference proceedings](#conference-proceedings) · [working papers and others](#working-papers) · [PhD thesis](#thesis)
    design:
      columns: '1'
  - block: collection
    id: journal-articles
    content:
      title: Peer-reviewed journal articles
      count: 0
      filters:
        folders: [publications]
        publication_type: article-journal
    design:
      view: citation
  - block: collection
    id: book-chapters
    content:
      title: Book chapters
      count: 0
      filters:
        folders: [publications]
        publication_type: chapter
    design:
      view: citation
  - block: collection
    id: conference-proceedings
    content:
      title: Conference proceedings
      count: 0
      filters:
        folders: [publications]
        publication_type: paper-conference
    design:
      view: citation
  - block: collection
    id: working-papers
    content:
      title: Working papers and others
      count: 0
      filters:
        folders: [publications]
        publication_type: manuscript
    design:
      view: citation
  - block: collection
    id: thesis
    content:
      title: PhD thesis
      count: 0
      filters:
        folders: [publications]
        publication_type: thesis
    design:
      view: citation
---
