# Session guide: the Broad Street Pump research task

This guide is for tutors running the task with undergraduate research methods students. It covers setting up, what students see at each step (with screenshots), how to support them, what good work looks like, and how to wrap up the session.

There's a companion video for tutors in `out-puts/videos/tutor-guide-explainer.mp4`. The student explainer video, `out-puts/videos/broad-street-pump-explainer.mp4`, can be shared with students before or during the session.

The guide includes the answer, so share it with tutors only. Pump letters are shuffled every time the page loads, so the letters in these screenshots won't match what students see.

## Contents

1. [What the task is for](#1-what-the-task-is-for)
2. [Before the session](#2-before-the-session)
3. [Running the session](#3-running-the-session)
4. [The student workflow, step by step](#4-the-student-workflow-step-by-step)
5. [Supporting students](#5-supporting-students)
6. [What good work looks like](#6-what-good-work-looks-like)
7. [Wrapping up](#7-wrapping-up)
8. [What students should take away](#8-what-students-should-take-away)
9. [Troubleshooting](#9-troubleshooting)

## 1. What the task is for

Students take the role of Dr John Snow during the 1854 cholera outbreak in Soho. They use the real deaths and pump locations digitised from Snow's 1855 map, plus short interviews, to work out which pump caused the outbreak.

The pump itself is a hook. What matters is how Snow reached his answer, because the same moves sit behind most research that uses data. By the end, students should be able to:

- explain how two competing hypotheses (bad air or contaminated water) predict different patterns in the data
- use simple spatial analysis: nearest-pump areas, distance and density
- recognise comparison groups and natural experiments in observational data
- explain why exceptions and outliers need investigating
- combine numbers and people's accounts in one argument (mixed methods)
- think critically about how data was collected and what might be missing

The task doesn't set a time limit. Some students will move quickly and others will want to explore, so let them work at their own pace.

## 2. Before the session

### Share the link

The task is a single page, `index.html`. With GitHub Pages switched on for the repository, it lives at:

`https://martinsolent.github.io/Snow-cholera-map-research-task/`

In Moodle, either add that address as a URL resource or embed it in a Page with an `<iframe>`. If you upload `index.html` to Moodle on its own, the task still works, but the intro will be silent because the sound file lives in `out-puts/audio/`.

### Check the sound

The intro has a soundscape of a busy Victorian street. Browsers only play sound after a click, which is why the intro starts with a **Begin** button. If you're in a computer lab, check that the machines have sound and that students have headphones. Without sound the task still works fine.

### Work through it yourself

Do the whole task once, including a deliberately wrong verdict and the closing sequence. It's the best way to know where students will get stuck and what the hints say.

### Decide what students submit

The README asks for the copied report (pump chosen, evidence gathered, reasoning, and hints used) plus a 150–250 word reflection. Change this to fit your module if needed.

## 3. Running the session

A suggested flow:

1. **Set the scene.** Briefly introduce the 1854 outbreak and the idea of miasma, or play the student explainer video.
2. **Students open the task** and watch the intro.
3. **Students work through the task** individually or in pairs. Pairs work well because they argue about the evidence.
4. **Circulate and question.** Ask students why, not what (section 5 has prompts).
5. **Debrief together** once most students have solved it, using the discussion questions in section 7.
6. **Close on the research takeaways** (section 8) and explain what to submit.

## 4. The student workflow, step by step

### 4.1 The intro

Students click **Begin** to start a short animated intro with sound. They can turn the sound off or skip at any time.

![The intro's Begin screen](out-puts/images/session-guide/01-intro-begin.jpg)

The intro covers London's failing sewers, street pumps, the belief in miasma, and earlier cholera epidemics. It then shows deaths appearing on a map of Soho day by day, with a counter. The pumps aren't shown, so the intro doesn't give the answer away.

![The intro's map scene, with deaths mounting day by day](out-puts/images/session-guide/02-intro-map.jpg)

It ends with "You are Dr John Snow" and an **Enter task** button.

![The end of the intro](out-puts/images/session-guide/03-intro-enter.jpg)

### 4.2 The brief

The Brief tab explains the role, the two hypotheses (H1 miasma, H2 water) and how the task works. The evidence board at the bottom fills up as students work. The top bar shows the date, the evidence count, wrong calls, and the **Start again** button.

![The Brief tab, with the evidence board and top bar highlighted](out-puts/images/session-guide/04-brief.jpg)

### 4.3 Analyse

Students click a blue pump to select it. The panel shows how many deaths are nearer to that pump than to any other, and the average distance.

![Selecting a pump in the Analyse tab](out-puts/images/session-guide/05-select-pump.jpg)

The ring tool counts the deaths within a chosen radius and works out the density. The comparison table lists every pump, and students can sort it by clicking the column headings.

![The ring tool and the table comparing all pumps](out-puts/images/session-guide/06-ring-and-table.jpg)

The checkboxes above the map switch on extra layers: a density glow, deaths coloured by their nearest pump, the area each pump serves, and the real pump names.

![Map layers showing each pump's area and deaths coloured by nearest pump](out-puts/images/session-guide/07-map-layers.jpg)

> The "Show real pump names" checkbox reveals "Broad St". Students who already know the story may jump straight to it. If that happens, ask them to justify the answer from the evidence anyway. The reasoning is what's assessed, not the letter.

### 4.4 Interview

Students click the gold diamonds on the map, or the cards in the Interview tab, to gather local knowledge. There are five: the workhouse, the brewery, the death in Hampstead, the deaths that sit nearer another pump, and an examination of the water (which is inconclusive on purpose).

![Interviews with the workhouse and the brewery](out-puts/images/session-guide/08-interview.jpg)

### 4.5 Verdict

With at least three pieces of evidence, students can choose a pump and write one to three sentences explaining why.

![The verdict form](out-puts/images/session-guide/10-verdict.jpg)

A wrong call costs a day. The date moves on, the wrong pump is crossed out, and the message shows how many people really died that day in 1854.

![A wrong call](out-puts/images/session-guide/11-wrong-call.jpg)

### 4.6 Start again

**Start again** in the top bar clears the evidence, wrong calls and verdict, and shuffles the pump letters. Once a student has started, it asks for a second click to confirm. The intro doesn't replay.

![Start again asking for confirmation](out-puts/images/session-guide/12-start-again.jpg)

### 4.7 The right answer and the debrief

When students choose the right pump, the handle comes off, the real pump names appear and the Debrief tab opens.

![The handle removed and the debrief opened](out-puts/images/session-guide/13-handle-removed.jpg)

The debrief includes the epidemic curve. It tests the popular myth that removing the handle ended the outbreak: deaths had peaked on 2 September and were already falling by the 8th.

![The epidemic curve in the debrief](out-puts/images/session-guide/14-epidemic-curve.jpg)

### 4.8 The closing sequence

At the bottom of the debrief, after the discussion questions, a button opens the closing sequence: **What Snow's work means for research**.

![The button that opens the closing sequence](out-puts/images/session-guide/15-research-button.jpg)

Students step through six scenes with Next and Back. One scene shows that disease maps existed before Snow.

![Timeline of disease mapping before Snow](out-puts/images/session-guide/16-closing-timeline.jpg)

Another covers his "grand experiment": deaths per 10,000 houses supplied by two London water companies.

![The grand experiment](out-puts/images/session-guide/17-closing-grand-experiment.jpg)

Then how the same methods are used across subjects today.

![Snow's methods across disciplines](out-puts/images/session-guide/18-closing-disciplines.jpg)

It finishes with five questions to take into their own research.

![Five questions Snow would ask](out-puts/images/session-guide/19-closing-questions.jpg)

### 4.9 Copying the report

From the Verdict tab, **Copy my report** copies a summary to paste into the submission. It lists the pump chosen, wrong calls, hints used, the evidence gathered and the student's reasoning. If the browser blocks copying, the report appears on screen to copy by hand.

![The copied report](out-puts/images/session-guide/20-copy-report.jpg)

## 5. Supporting students

### The built-in help

The **Stuck? Get help** button in the bottom-right corner opens a panel that changes with each student's progress. It shows what to do next, with a button that opens the right tab. It also offers three hints, each a bit more specific, but none of them names the pump. Below those are tips on interviews and the map, and a short glossary.

![The help panel](out-puts/images/session-guide/09-help-panel.jpg)

If a student goes two minutes without making progress, a small prompt suggests the next step. It won't appear more than once every three minutes.

![The prompt that appears after a pause](out-puts/images/session-guide/21-nudge.jpg)

The report records how many hints a student used. Treat this as a signal for support, not a penalty.

### Common sticking points

| What you see | What to ask |
|---|---|
| A student picks a pump after clicking only one or two | "How does that pump compare with the others? What does the table say?" |
| A student has the answer but can't say why | "Which numbers support it? Which interview supports it?" |
| A student is thrown by the deaths near other pumps | "People walk along streets, not in straight lines. What did Snow find when he asked those households?" |
| A student doesn't see why the workhouse matters | "Did those people breathe the same air as the victims? Did they drink the same water?" |
| A student thinks the water test proves nothing | "Right, it didn't. So what is Snow's case resting on?" |
| A student keeps guessing after wrong calls | "Before you choose again, tell me what's changed in your evidence." |

## 6. What good work looks like

A strong submission:

- compares several pumps rather than settling on the first likely one
- uses at least one number (a count, a share or a density) and at least one interview as evidence
- explains why the workhouse and brewery matter: they shared the air but not the water
- deals with the exceptions instead of ignoring them
- reflects honestly on the limits of the data: straight-line distance, deaths plotted at home rather than where people spent their day, and a digitised map that holds 578 deaths against Snow's count of 596

Wrong calls aren't a problem in themselves. A student who made two wrong calls and can explain what they learned from them has done the task well.

## 7. Wrapping up

The debrief's discussion questions work well for a whole-group discussion. Here are notes on each.

1. **Snow wasn't the first to map disease. What did his analysis add?** Valentine Seaman mapped yellow fever in New York in 1798, and Robert Baker mapped cholera in Leeds in 1833. Snow used his map to test a hypothesis that could be proved wrong, then backed it with comparison groups, explained outliers and interviews.
2. **Straight-line distance gives about 219 deaths nearer another pump, but Snow's walking-route check found about 10. Why?** People walk along streets. The way you measure something shapes the evidence you get.
3. **Which evidence is correlational, and which is close to an experiment?** The clustering around one pump is correlational. The workhouse, the brewery and the south London water companies come close to natural experiments.
4. **What can't a map of home addresses show?** Where people worked, went to school or fetched water during the day. This links to the ecological fallacy and to errors in measuring exposure.
5. **How should we treat incomplete historical data?** Say what's missing, and check whether it could change the conclusion.
6. **Why do retellings simplify the story?** A single hero and a single dramatic act make a tidy story. They hide Whitehead's work, the falling death rate, and how long it took Snow's ideas to be accepted.

## 8. What students should take away

The closing sequence ends with five questions. Make sure students leave with them, because they apply in any discipline that uses data:

1. What is my hypothesis, and what result would show it's wrong?
2. What am I comparing against?
3. What do the exceptions in my data tell me?
4. Do the numbers tell the whole story, or do I need people's accounts too?
5. How was my data collected, and what might be missing from it?

You'll find the same thinking in public health (outbreak maps and contact tracing), economics (the 2021 Nobel prize went to Card, Angrist and Imbens for using natural experiments), criminology (crime hotspot mapping), computing and data science (clustering and heatmaps, including UX click maps), environmental science and the social sciences (surveys alongside interviews). Ask students to name an example from their own subject.

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| No sound in the intro | Check the device volume and the Sound button. If `index.html` was uploaded to Moodle without the audio file, the intro will be silent. Link to GitHub Pages instead. |
| A student wants to start over | Use **Start again** in the top bar. Reloading the page also works, but it replays the intro. |
| Copy my report does nothing | Some browsers block copying. The report then appears on screen to select and copy by hand. |
| The map is hard to use on a phone | It works on phones, but a laptop or tablet is easier. Pinch zoom isn't supported, so use the + and − buttons. |
| A student skipped the intro by mistake | Reload the page to see it again. |

## Data and sources

- Deaths, pumps, streets and daily counts: digitised from Snow's 1855 map by R. Dodson and W. Tobler, distributed in the R package HistData (maintained by M. Friendly).
- Snow, J. (1855). *On the Mode of Communication of Cholera* (2nd ed.). London: John Churchill.
- London Museum, *John Snow, cholera and the Broad Street pump*: https://www.londonmuseum.org.uk/collections/london-stories/john-snow-cholera-broad-street-pump/
- UCLA Fielding School of Public Health, *John Snow* site: https://epi-snow.ph.ucla.edu/
- The Nobel Prize, *The Prize in Economic Sciences 2021: popular information*: https://www.nobelprize.org/prizes/economic-sciences/2021/popular-information/
