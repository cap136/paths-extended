# PATHS Extended

Games, Stand or Sit, printable worksheets, and cue and response cards for PATHS Units 1 to 10 (Lessons 1 to 48).

Live site: https://cap136.github.io/paths-extended/

- `index.html`: the app (games, Adapt panel, worksheets, cards)
- Unit pages: each unit opens with its own look (cork board, stop lights, feelings faces, stepping stones, friendship chain, waves, notebook, gift boxes, lockers, kindness quilt) and a menu: Lessons, Slides, Games, Print, Books and videos, Lesson Planner. Links: `#u3`, `#u3-slides`, `#u3-games`, `#u3-print`, `#u3-books`, `#u3-plan`. Change a unit's look, colors or picture in `UT` in `index.html`.
- Lesson pages use their unit's look too: a matching cover with the big question, a menu (Games, Whole class, Print, Slides and books, Open my slides, Add to my Lesson Planner), activity cards in the unit's style, and Back/Next lesson buttons.
- Slides: your own Canva decks from `data/resources.js` (`DECKS`, and `SLIDE` for where each lesson starts). Lesson pages have an **Open my slides** button.
- `data/unitNN.js`: one file of games per unit. Add a lesson by copying a block in the same format.

## Lesson Planner link

Each lesson page has an **Add to my Lesson Planner** button. It opens the [Lesson Planner](https://cap136.github.io/LessonPlanner/) PATHS add-on with that lesson ready to add to a plan.

- `planner/paths-lessons.json` is the lesson list the planner reads (units, lessons, big questions, games, printables, read-alouds and links). **After adding or changing lessons, rebuild it:** `node tools/build-planner-feed.js . planner/paths-lessons.json`
- Using your own copy of the planner? Open this site once with `?planner=https://YOURNAME.github.io/LessonPlanner/` and the buttons remember it.
