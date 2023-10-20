This pages blog posts and project files lie under `/content`. Each section has its own subsection (ie. `/content/blog`). 

Each file is run under `*.mdx` file

# New Article Template 

(required fields have placeholders)

```
---
title: done
description: publish or die
repository: 
url: https://youtu.be/bJQj1uKtnus
date: 
published: true
---

[content]
```

# Highlighting Articles
It is important that there are all 3 highlighted articles being used. 

Go to the respective sections `page.tsx` file under `/app/*/page.tsx:25` and add the slug of the highlighted articles in the `const featured` and `const top2/3`.  Do not add `.mdx`.

