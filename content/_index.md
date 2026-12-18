---
title: ''
summary: ''
date: 2026-12-18
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      phd:
        title: 'PhD opportunities'
        text: 'I am looking for motivated PhD students to work with me on the projects below. If you are interested, please email me with your CV and academic transcripts.'
        projects:
          - title: 'Shared autonomous vehicle systems'
            summary: 'Optimising the operation of shared autonomous vehicles (SAVs), especially electric SAVs.'
          - title: 'Transport resilience in New Zealand'
            summary: 'Assessing and improving transport resilience, including the use of big data such as mobile phone data for smart infrastructure recovery.'
        email: minh.kieu@auckland.ac.nz
      collaboration:
        title: 'Industry collaboration'
        text: 'I am also open to research collaboration and consultancy opportunities with industry. Please get in touch by email.'
        email: minh.kieu@auckland.ac.nz
      current_projects: true  # show current research projects instead of education (site override)
      button:
        text: Download CV
        url: /cv.pdf
      headings:
        about: ''
        education: 'Current research'
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: false  # the whole site has one tint instead (assets/css/custom.css)
      name:
        size: md
      avatar:
        size: large
        shape: portrait  # whole photo, uncropped (site override)

  - block: markdown
    content:
      title: 'My research'
      subtitle: ''
      text: |-
        I am the Founder and Director of the [Transport Analytics Research Lab (TARLab)](https://transportanalytics.nz), the Future & Intelligent Transport Systems Lead at the [Transport Research Centre](https://trc.co.nz), and Programme Director for the Master of Civil Engineering at the University of Auckland.

        My research uses data analytics and computer simulation to solve complex urban problems. In data analytics, I adapt and develop machine learning methods to analyse big data about individuals, such as smart card, mobile phone and social media data. In computer simulation, I specialise in data-driven agent-based models and digital twins: simulations of many different agents interacting with each other, which help to explain complex urban systems.

        I have helped to develop and deliver large research projects, such as the ERC Horizon 2020 project [DUST](https://dust.leeds.ac.uk/) in the UK, the NSW Premier's Innovation Initiative in Australia, and the MBIE Endeavour programme on wirelessly powered transport in New Zealand. See my [research projects](/projects/).

        **Prospective PhD students.** I am looking for motivated PhD students to work with me on topics that combine data analytics, machine learning and AI with computer simulation to solve complex urban transport problems. Students with a high GPA have a good chance of a [University of Auckland Doctoral Scholarship](https://www.auckland.ac.nz/en/study/scholarships-and-awards/scholarship-types/postgraduate-scholarships/doctoral-scholarships.html). I also welcome applications from students with country-specific scholarships, such as Vietnam's VIED and China's CSC ([more information](https://www.auckland.ac.nz/en/study/international-students/scholarships-loans-and-funding/country-specific-scholarships-and-funding0.html)).
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Selected publications
      text: 'See [all publications](/publications/) or my [Google Scholar profile](https://scholar.google.com/citations?user=mjpqmUsAAAAJ).'
      filters:
        folders:
          - publications
        featured_only: true
      count: 6
    design:
      view: citation

  - block: collection
    id: talks
    content:
      title: Recent talks
      text: ''
      count: 4
      filters:
        folders:
          - events
    design:
      view: date-title-summary

  - block: collection
    id: news
    content:
      title: News
      subtitle: ''
      text: ''
      page_type: blog
      count: 5
      filters:
        author: ''
        category: ''
        tag: ''
        exclude_featured: false
        exclude_future: false
        exclude_past: false
        publication_type: ''
      offset: 0
      order: desc
    design:
      view: date-title-summary
      spacing:
        padding: [0, 0, 0, 0]
---
