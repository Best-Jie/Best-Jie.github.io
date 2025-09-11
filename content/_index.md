---
# Leave the homepage title empty to use the site title
title: 
date: 2022-10-24
type: landing

sections:
  - block: hero
    content:
      title: |
        南京理工大学 \
        智能媒体分析实验室
      image:
        filename: welcome.jpg
      text: |
        <br>

        The **智能媒体分析实验室 Research Group** has been a center of excellence for Artificial Intelligence research, teaching, and practice since its founding in 2016.
  
  - block: people
    content:
      title: 
      user_groups:
        - Home
      sort_by: Params.index
      sort_ascending: true
      filters:
        folders:
          - people
      more_text: 更多...
      more_link: /people/
    design:
      view: card
      columns: '1'
      show_interests: false
      show_role: true
      show_social: true
  
  # - block: collection
  #   content:
  #     title: Latest News
  #     subtitle:
  #     text:
  #     count: 5
  #     filters:
  #       author: ''
  #       category: ''
  #       exclude_featured: false
  #       publication_type: ''
  #       tag: ''
  #     offset: 0
  #     order: desc
  #     page_type: post
  #   design:
  #     view: card
  #     columns: '1'
  
  - block: collection
    id: home-publications
    content:
      title: "<span style='font-size: 0.75em; white-space: nowrap;'>Recent Publications</span>"
      count: 5
      filters:
        folders:
          - publication
    design:
      view: publications-citation 
      columns: '2'
    extra:
      footer: |
        <div style="text-align: right; margin-top: 1rem;">
          <a href="/publication/" style="color:#155287; font-weight: 500; text-decoration: none;">
            
          </a>
        </div>

  # - block: markdown
  #   content:
  #     title:
  #     subtitle:
  #     text: |
  #       {{% cta cta_link="./people/" cta_text="Meet the team →" %}}
  #   design:
  #     columns: '1'
---
