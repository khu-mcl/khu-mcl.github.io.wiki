`/_lab_meeting/` 폴더에 작성

```markdown
---
layout: posts
prev: lab_meeting
# 여기부터 수정
title: "[IEEE ‘20] Cell On/Off Parameter Optimization for Saving Energy via Reinforcement Learning"
date: 2024-05-10 00:41:09
name: 김건
URL: https://ieeexplore.ieee.org/document/9682160
file: /assets/lab_meeting/files/1.pdf
teaser: /assets/lab_meeting/teasers/1.png
keywords: [Cell on/off, Energy-saving, Network, Artificial Intelligence,]
---
```

아래는 건들지 말고

```markdown
> **발제자**: {{ page.name }}
>
> **발제일**: {{ page.date | date: "%Y년 %m월 %d일" }}
>
> **키워드**: {% for keyword in page.keywords %} [{{ keyword }}] {% endfor %}
>
> **URL**: [{{ page.URL }}]({{ page.URL }}){:target="_blank"}
>
> **발표자료**: {% if page.file %} [PDF]({{ page.file }}){:target="_blank"} {% endif %}
```

그 아래에 내용 작성