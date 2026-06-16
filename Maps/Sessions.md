---
up:
  - "[[Home]]"
related:
  - "[[Add]]"
created: 2026-06-15
obsidianUIMode: preview
in:
  - "[[Views]]"
---
Sorted and dealt with Session notes that can now lay to rest

> [!activity]+ ## Latest Sessions
> This view looks at the 10 newest notes in your **Sessions** folder. 
>
> ```dataview
> TABLE WITHOUT ID
>  file.link as "",
>  (date(today) - file.cday).day as "Days alive"
>
> FROM "Sessions" and -#x/readme
>
> SORT file.cday desc
>
> LIMIT 10
> ```

