# The Broad Street Pump: a cholera research task

An interactive map task for undergraduate **research methods**. Students take the role of Dr John Snow during the 1854 cholera outbreak in Soho, London. They analyse real data and gather local evidence to work out which water pump caused the outbreak.

- **Files:** `index.html` holds the whole task (HTML, CSS and JavaScript, no internet connection needed). The intro soundscape is `out-puts/audio/victorian-street.mp3`; without it the task still works, just silently. The student explainer video and its captions are in `out-puts/videos/`.
- **For tutors:** the [tutor session guide](https://martinsolent.github.io/Snow-cholera-map-research-task/session-guide.html) opens as a normal web page. It walks through setting up, every step students see (with screenshots), support, expectations and the wrap-up, and it has the tutor explainer video at the top. There is also a [Markdown copy](session-guide.md) if you prefer to read it on GitHub. The guide gives away the answer, so share it with tutors only.
- **Slides:** a short introduction deck for the start of the session (8 slides). Download it as an editable [PowerPoint file](https://martinsolent.github.io/Snow-cholera-map-research-task/out-puts/slides/john-snow-intro-slides.pptx) (it opens in PowerPoint, Keynote or Google Slides, and includes speaker notes) or as a [PDF](https://martinsolent.github.io/Snow-cholera-map-research-task/out-puts/slides/john-snow-intro-slides.pdf). It does not reveal the answer, so it is fine to show to students.
- **Works in:** any modern browser on desktop or tablet. It can be hosted on GitHub Pages or embedded in Moodle.

---

## 1. Background

In late August 1854, cholera broke out around Broad Street (now Broadwick Street) in Soho. More than 500 people died in about ten days. At the time, most doctors believed in **miasma theory**: that disease spread through foul air.

John Snow, a London physician, thought cholera spread through **contaminated water**. To test this, he:

1. **Mapped the deaths.** He plotted each death at the victim's home and found they clustered around one public pump.
2. **Used local knowledge.** With help from the Reverend Henry Whitehead, he talked to residents to find out where they actually got their water.
3. **Explained the exceptions.**
   - A workhouse right next to the pump had very few deaths because it had its own well.
   - Brewery workers drank beer, or water from the brewery's own well, and none of them died.
   - A woman who died in Hampstead, miles away, had Broad Street water brought to her every day.
4. **Persuaded the authorities** to remove the pump handle on 8 September 1854.

Snow was not the first person to map disease. His work is a landmark because he **combined spatial data with qualitative evidence to test a hypothesis**, which is a core idea in research methods.

> **A note on the popular story:** deaths had already peaked (2 September) and were falling before the handle was removed. Many residents had also fled the area. Removing the handle probably helped, but the data alone can't prove that it ended the outbreak. The task's debrief asks students to think about this.

---

## 2. Learning outcomes

By the end of the activity, students should be able to:

- Explain how **competing hypotheses** (miasma vs water) predict different patterns in data
- Use simple **spatial analysis**: nearest-facility areas (Voronoi/Thiessen polygons), distance, and density
- Recognise **natural experiments** and **control groups** in observational data
- Explain why **outliers and exceptions** must be investigated, not ignored
- Combine **quantitative** (map) and **qualitative** (interview) evidence in a **mixed-methods** argument
- Reflect critically on **data quality**, measurement choices and the limits of historical data

---

## 3. Student instructions

### The intro
When the page opens, click **Begin** to start a short animated intro that takes you back to London in 1854. It has a soundscape of a busy Victorian street, so turn your sound on. You can turn it off with the **Sound** button. When the intro finishes, click **Watch the introduction video** for a short video that explains the task (use the CC button for captions), or click **Enter task** to go straight in. You can skip it at any time with **Skip intro** or the Esc key. Using **Start again** takes you straight back to the task without replaying the intro.

The same video is also on its own page, [`video.html`](video.html), with a transcript and a **Go to the task** button. A link to it is in the Brief tab.

### Your role
You are Dr John Snow. You need to find out which of the 13 pumps is causing the outbreak and convince the parish Board of Guardians to close it.

The pumps are labelled **A to M at random** each time the task loads, so you can't guess from the names. You need to work it out from the evidence.

### The map
| Symbol | Meaning |
|---|---|
| Red dot | One death, plotted at the victim's home |
| Blue circle with a letter | A public water pump |
| Gold diamond | A place you can investigate (interview) |

- **Zoom:** scroll, or use the **+ / −** buttons. Use **↺** to reset the view.
- **Pan:** click and drag the map.
- **Inspect:** hover over or click any dot or pump.
- **Start again:** the button in the top bar takes you back to the beginning. It clears your evidence, any wrong calls and your verdict, and shuffles the pump letters. If you've already started, click it twice to confirm.

### Getting help
If you're stuck, click **Stuck? Get help** in the bottom-right corner. The help panel shows:
- **What to do next**, based on how far you've got, with a button that takes you to the right tab
- **Hints for finding the pump**. There are three, and each one gives a little more away. None of them names the pump.
- Tips on making sense of the interviews and using the map, and a short glossary of terms such as miasma, nearest-pump area and outlier

If you go a couple of minutes without making progress, a small prompt suggests what to try next. You can ignore it. The number of hints you used is included in your copied report.

### Step 1: Brief
Read the background and the two hypotheses:
- **H1, miasma:** deaths should follow bad smells, low ground and wind.
- **H2, water:** deaths should centre on a single water source.

Keep an eye on your **evidence board**. It fills up as you investigate.

### Step 2: Analyse
- **Click pumps** on the map (or rows in the table) to see how many deaths are nearer to that pump than to any other.
- **Compare all pumps** in the table. Click a column heading to sort it.
- **Use the ring tool.** Draw a circle around a pump, or around any point on the map, and change the radius. It counts the deaths inside and works out the density.
- **Try the map layers:**
  - *Density glow* shows where deaths concentrate
  - *Colour deaths by nearest pump* colours each death by its closest pump
  - *Nearest-pump areas* shows the area each pump serves

### Step 3: Interview
Click the gold diamonds on the map, or the cards in the **Interview** tab, to gather local knowledge:
- The Poland Street workhouse
- The brewery
- The death in Hampstead
- Deaths that sit nearer another pump
- An examination of the water

For each one, ask yourself: **does this support H1 or H2, and why?**

### Step 4: Verdict
- You need **at least 3 pieces of evidence** before the Board will listen.
- Choose a pump and write **1–3 sentences** explaining your reasoning, citing your evidence.
- **Be careful:** a wrong call costs a day, and the task shows how many people really died that day.
- Use **Copy my report** to save your answer for submission.

### Step 5: Debrief
When you identify the right pump, the handle comes off and the **Debrief** tab opens. It shows:
- The real pump names
- The epidemic curve, with a table view
- What made Snow's argument work
- Discussion questions for your seminar
- A button that opens a closing sequence, **What Snow's work means for research**. Step through it with **Next** and **Back** (or the arrow keys). It covers who mapped disease before Snow, what he did differently, his "grand experiment" with the south London water companies, how the same methods are used across subjects today, and five questions to take into your own research.

### Your outcome
Your outcome depends on how much evidence you gathered and how many wrong calls you made: **Chief Medical Officer**, **Epidemiologist**, **Inquiring Physician** or **Persistent Investigator**. Aim for at least 6 pieces of evidence and no wrong calls.

---

## 4. What to submit

Paste your copied report into the submission area. It should include:

1. The pump you chose
2. The evidence you gathered
3. Your written reasoning
4. How many hints you used (added automatically)

Then add a short reflection (150–250 words) answering:

- Which single piece of evidence was most persuasive, and why?
- What are the limitations of this data and method?

---

## 5. Seminar discussion questions

1. Snow wasn't the first to map disease. What did his analysis add beyond plotting dots?
2. Straight-line distance puts about 219 deaths nearer another pump, but Snow's walking-route check found about 10. How do measurement choices change the evidence?
3. Which parts of the evidence are correlational, and which come close to a natural experiment? What would a modern study add?
4. Deaths are plotted at home addresses. What do people do during the day that the map can't show? (Think about the ecological fallacy and exposure misclassification.)
5. The digitised map has fewer deaths (578) than Snow's own count (596). How should researchers handle incomplete or digitised historical data?
6. Why do popular retellings turn this into a simple story? What gets lost?

---

## 6. Notes for tutors

- **The answer** is the Broad St pump. It's in the middle of the cluster, and about 62% of the deaths are nearer to it than to any other pump.
- **Pin locations:** the workhouse and brewery pins are approximate. They're placed in gaps in the death data near the pump, not at surveyed addresses.
- **Distance:** "nearest pump" uses straight-line distance. Snow used walking routes, and this difference is a useful discussion point.
- **Simplifications:** the clues are written in plain language and simplify a long and complicated investigation. Workhouse figures vary between sources (530–535 inmates).
- **Hosting:**
  - *GitHub Pages:* commit the HTML file to your repository and link to it.
  - *Moodle:* upload it as a File resource set to "open", or embed it in a Page using an `<iframe>` pointing at the hosted URL.
- **If the intro video won't play** (for example on a locked-down university machine or network): the task shows a message with a link to the video page, a download link and a transcript, and students can still enter the task. Reasons it can fail include a network filter blocking video files, a browser or policy that blocks media, or an old browser. Trying another browser or a personal device usually works. The animated intro also skips its motion if the computer is set to reduce animations (a common setting on managed machines), and goes straight to the buttons.
- **Repeating the task:** the pump letters are re-shuffled every time the page loads, so students can repeat it or compare their results.

---

## 7. Data and sources

- **Data:** 578 deaths, 13 pumps, the street layout and daily death counts, digitised from Snow's 1855 map by R. Dodson and W. Tobler (NCGIA). Distributed in the R package **HistData** (`Snow.deaths`, `Snow.pumps`, `Snow.streets`, `Snow.dates`), maintained by M. Friendly.
- Snow, J. (1855). *On the Mode of Communication of Cholera* (2nd ed.). London: John Churchill.
- Koch, T. & Denike, K. (2009). Crediting his critics' concerns: Remaking John Snow's map of Broad Street cholera, 1854. *Social Science & Medicine*, 69, 1246–1251.
- UCLA Fielding School of Public Health, *John Snow* site: https://epi-snow.ph.ucla.edu/
- Cholera and the Thames, *Dr John Snow and Reverend Whitehead*: https://www.choleraandthethames.co.uk/cholera-in-london/cholera-in-soho/
- HistData documentation: https://rdrr.io/cran/HistData/man/Snow.html

---

## 8. Licence

- **`index.html`** (the task, with its embedded data) is released under the **GNU General Public License v3.0**. See [`LICENSE`](LICENSE). The Snow data comes from the HistData R package, which is licensed GPL-2 or GPL-3, so the page that contains it is shared under the GPL too.
- **Everything else** (this README, the tutor session guide, the slides, the videos and captions, the audio and the screenshots) is released under the **MIT licence**. See [`LICENSE-MIT`](LICENSE-MIT).
- Facts about the 1854 outbreak are credited to the sources in section 7. No images from those sources are reused here.
