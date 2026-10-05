---
obsidianUIMode: preview
---

Your launchpad and home base. That's here. That's **home**.

> [!Map]- # Atlas
> > *Where would you like to go, and where does new stuff belong?*
> 
> - To do inspired work, go to [[Add]] and [[Relate]].
>   
> ![[mckie-ship-and-sea-mid-narrow-.jpg|400]]
> - IT, servers, networking, device management » [[IT Infrastructure MOC]]
> - Python, OOP, functional programming » [[Python & OOP MOC]]
> - GTNH and other games » [[GTNH MOC]]
> - Not sure yet? Drop it in [[Add]] — it'll cool off there until it's ready to be filed.
> - For training, [[Ideaverse Map]].
>
> > [!Box]+ ### Recently touched (last 30 days)
> > ``` dataview
> > TABLE WITHOUT ID
> >  file.link as "",
> >  file.mtime as "Updated"
> > FROM "Atlas" OR "Efforts" OR "Sessions"
> > WHERE file.mtime >= date(today) - dur(30 days)
> > SORT file.mtime desc
> > LIMIT 15
> > ```

> [!Calendar]- # Calendar
> > *What's on your mind?* 
> 
> - To journal, focus your day, or to capture a spark, hit `Cmd-d` or `Ctrl-d`.
> - To capture specific type of things, go to [[Logs (Example)|Logs]].
>   
> ![[robert-mccall-space-ship-launch-narrower.png|400]]
> - To broadly reflect, go to [[Plan and Review]].
> - To learn more about time travel, go to [[Calendar]].

> [!Training]- # Efforts
> > *What can you work on?* 
> 
> For a concentrated view, go to [[Efforts]].
> 
> Use this to keep priorities in order and the quickly adjust your bandwidth as needed. 
> 
> > [!Box]+ ### 🔥 On
> > ``` dataview
> > TABLE WITHOUT ID
>  > file.link as "",
>  > rank as "Rank"
> > FROM "Efforts/On"
> > SORT rank desc
> > ```
> 
> > [!Box]+ ### ♻️ Ongoing
> > ``` dataview
> > TABLE WITHOUT ID
> > file.link as "",
> > rank as "Rank"
> > FROM "Efforts/Ongoing"
> > SORT rank desc
> > ```
> 
> > [!Box]- ### 〰️ Simmering
> > Efforts can easily move from `on` to `simmering` in the background.
> > 
> > ``` dataview
> > TABLE WITHOUT ID
> > file.link as "",
> > rank as "Rank"
> > FROM "Efforts/Simmering"
> > SORT rank desc
> > ```
> 
> ![[robert-mccall-black-hole-concept-art copy.jpg|400]]

![[pale-blue-dot-banner.jpg]]



