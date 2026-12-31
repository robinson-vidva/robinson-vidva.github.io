---
name: Robinson Vidva
description: A research record set out like a reagent data sheet, in the logo's navy and sky.
colors:
  navy: "#083868"
  navy-deep: "#062a4f"
  sky: "#35c0ed"
  sky-pale: "#d6f0fb"
  band-soft: "#cfe2f3"
  link: "#0a4c8a"
  ink: "#0b2038"
  ink-soft: "#43546b"
  sheet: "#ffffff"
  tint: "#eef6fb"
  rule: "#cbd9e6"
  rule-strong: "#8fa5bb"
  danger: "#a3261f"
  ok: "#17603c"
typography:
  display:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(2.9rem, 7vw, 5.5rem)"
    fontWeight: 600
    lineHeight: 0.98
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.9rem"
    fontWeight: 600
    lineHeight: 1.15
  title:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 600
    lineHeight: 1.15
  lead:
    fontFamily: "'Hanken Grotesk', 'Segoe UI', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "'Hanken Grotesk', 'Segoe UI', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.6
  small:
    fontFamily: "'Hanken Grotesk', 'Segoe UI', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.01em"
  nav:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 500
  display-home:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(2.9rem, 8vw, 6rem)"
    fontWeight: 600
  display-article:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "clamp(2.3rem, 5vw, 3.6rem)"
    fontWeight: 600
  title-large:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.75rem"
    fontWeight: 600
  ui:
    fontFamily: "'Barlow Semi Condensed', 'Arial Narrow', 'Helvetica Neue', Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
rounded:
  none: "0"
spacing:
  gutter: "clamp(1.25rem, 4vw, 2.5rem)"
  label-col: "15rem"
  label-gap: "3rem"
  row: "1.05rem"
  section: "4rem"
  section-mobile: "3rem"
components:
  band:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.sheet}"
    typography: "{typography.display}"
    padding: "clamp(2.5rem, 6vw, 4.5rem) 0"
  button-primary:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.sheet}"
    rounded: "{rounded.none}"
    padding: "0.7rem 1.3rem"
  button-primary-hover:
    backgroundColor: "{colors.navy-deep}"
    textColor: "{colors.sheet}"
  button-outline:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.navy}"
    rounded: "{rounded.none}"
    padding: "0.7rem 1.3rem"
  button-outline-hover:
    backgroundColor: "{colors.sky-pale}"
    textColor: "{colors.navy-deep}"
  button-band:
    backgroundColor: "{colors.sky}"
    textColor: "{colors.navy-deep}"
    rounded: "{rounded.none}"
    padding: "0.7rem 1.3rem"
  button-band-hover:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.navy-deep}"
  button-band-outline:
    textColor: "{colors.sheet}"
    rounded: "{rounded.none}"
    padding: "0.7rem 1.3rem"
  button-band-outline-hover:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.navy-deep}"
  tag:
    backgroundColor: "{colors.sky}"
    textColor: "{colors.navy-deep}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.22rem 0.55rem"
  tag-outline:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.navy}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.22rem 0.55rem"
  tag-solid:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.sheet}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0.22rem 0.55rem"
  chip:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "0.2rem 0.6rem"
  input:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0.6rem 0.8rem"
  callout:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "1rem 1.2rem"
  footer:
    backgroundColor: "{colors.navy-deep}"
    textColor: "{colors.band-soft}"
    typography: "{typography.small}"
    padding: "2.75rem 0"
---

# Design System: Robinson Vidva

## Overview

**Creative North Star: "The Reagent Data Sheet"**

The site is laid out like the data sheet that comes with a reagent: one solid band at the top says what the page is, and below it the facts sit in ruled rows and small tables with a label on the left. Nothing is decorated. A reader checking the record should be able to see who this is, how large the record is, and where the papers, tools and CV are, without hunting.

Everything is built from two colours taken from the bird logo, a deep navy and a bright sky blue, on a white sheet. Lines do the organising: a heavy line starts each section, thin lines separate the rows inside it. Corners are square, there are no cards floating on shadows, and nothing moves except a quick colour change when you point at a link or button. Text is set large so it reads comfortably on a laptop and a phone.

The system refuses the centred academic hero with small grey text. It also refuses looking like a startup page or a generic template, and it refuses being decorative on one side or plain and dense on the other.

**Key Characteristics:**
- One navy band names every page; the home band also carries the six-row record table.
- A 2px ink line above each section, with the section heading in a 15rem column on the left on wide screens.
- 1px lines between rows; no boxes around content.
- Two colours only, navy and sky, plus shades of them.
- Square corners everywhere.
- Condensed titles and labels (Barlow Semi Condensed), a plain reading face at 19px (Hanken Grotesk).
- Numbers line up in columns (tabular figures).
- No motion beyond small colour transitions.

## Colors

The palette is the logo's navy and sky blue and nothing else; every other colour is a lighter or darker shade of one of them.

### Primary
- **Logo Navy** (#083868): the page band, primary buttons, the solid "Patent" tag, the active page in pagination, focus outlines on the white sheet.
- **Deep Navy** (#062a4f): the footer, the hover state of navy buttons, text on sky-coloured tags and buttons.

### Secondary
- **Logo Sky** (#35c0ed): the mark under the current page in the navigation, the filled label tags, the main button on the band, the thick underline that appears when a link is hovered, text selection, focus outlines on the band and footer.
- **Pale Sky** (#d6f0fb): the highlight behind the owner's name in author lists, hover fill for outlined buttons and page numbers.

### Neutral
- **Ink** (#0b2038): body text, headings, the 2px section lines. A very dark navy, not black.
- **Soft Ink** (#43546b): secondary text such as author lists, dates and descriptions.
- **Link Navy** (#0a4c8a): text links on the white sheet.
- **Sheet** (#ffffff): the page background and text on the band.
- **Tint** (#eef6fb): the fill of chips and callouts.
- **Rule** (#cbd9e6): light 1px lines (under the navigation, inside tool entries, chip and callout borders).
- **Strong Rule** (#8fa5bb): the 1px line between rows in lists, and input borders.
- **Band Soft** (#cfe2f3): secondary text on the navy band and in the footer; at 40% opacity it is also the line colour inside the band's record table.

### Status (contact form only)
- **Error Red** (#a3261f) and **Success Green** (#17603c): the message under the contact form and the border of a field that failed. They are the only colours outside the logo palette and appear nowhere else.

### Named Rules
**The Two Inks Rule.** Every colour on a page is the logo's navy (#083868), the logo's sky (#35c0ed), or a shade of one of them. The contact form's error and success text is the single exception.

**The Sky Marks Rule.** Sky is a marker, not a background: it shows where you are (active navigation), what kind of thing a row is (tags), and what you are pointing at (hover underline). It never fills a section.

## Typography

**Display Font:** Barlow Semi Condensed, weights 500 and 600 (fallback: Arial Narrow, Helvetica Neue, Arial)
**Body Font:** Hanken Grotesk, variable, used at 400 and 600 with italics (fallback: Segoe UI, Helvetica Neue, Arial)
**Mono Font:** the system monospace stack, for code in articles only

Both typefaces are self-hosted from `fonts/`. The condensed face gives titles and labels the compact, catalogue look of a printed data sheet; the reading face is plain and open so long text stays comfortable.

### Hierarchy
- **Display** (600, clamp(2.9rem, 7vw, 5.5rem), line-height 0.98, tracking -0.01em): the page name in the navy band. The home page goes up to 6rem; article titles use clamp(2.3rem, 5vw, 3.6rem).
- **Headline** (600, 1.9rem, 1.75rem on phones, line-height 1.15): section headings, which sit in the left label column on wide screens.
- **Title** (600, 1.45rem): entry names inside a section, such as a project, a job or a tool. Articles in the index use the large title (1.75rem).
- **Lead** (400, 1.45rem, line-height 1.45, up to 56 characters wide): the opening paragraph of a page. The line under the page name in the band uses clamp(1.25rem, 2.2vw, 1.45rem).
- **Body** (400, 1.1875rem = 19px on desktop, 1.125rem = 18px below 768px, line-height 1.6, up to 70 characters wide): all reading text. Article pages read slightly larger (1.25rem, line-height 1.7).
- **Small** (400, 1rem): dates, tool sources, form hints, captions, the footer. Nothing on the site is set smaller than 1rem.
- **Label** (600, 1rem, tracking 0.01em, sentence case): tags. The same condensed face at 1.125rem is used for buttons, form labels and periods on timeline rows, and at 1.25rem for navigation.

### Named Rules
**The One Scale Rule.** Sizes come from the `--fs-*` variables in `style.css`: 1, 1.125, 1.1875 (body), 1.25, 1.45, 1.75 and 1.9rem, plus the display sizes. Don't add a size in between.

**The Two Faces Rule.** Barlow Semi Condensed is for anything you scan (titles, labels, buttons, navigation). Hanken Grotesk is for anything you read. Neither does the other's job.

**The 16px Floor Rule.** No text is smaller than 1rem. Secondary information is made quieter with Soft Ink, not with a smaller size.

**The Aligned Figures Rule.** Wherever numbers appear in tables, counts, dates, periods and page numbers, they use tabular lining figures so digits line up.

## Layout

The page is a single column up to 80rem wide with a side margin of clamp(1.25rem, 4vw, 2.5rem). From the top, every page has the same three parts: a white navigation bar with the logo on the left, the navy band, then the white sheet.

- **Band.** Full width, navy, left-aligned, with clamp(2.5rem, 6vw, 4.5rem) of space above and below. On most pages it is two columns: the page name and one line on the left, and a short note (or, on the home page, the record table) on the right in a column 18rem to 27rem wide. Article pages use a single 48rem column.
- **Sections.** Each section on the sheet starts with a 2px ink line. At 992px and wider the section heading sits in a 15rem column on the left and the content in the remaining space, with a 3rem gap. Below 992px the heading stacks above the content. Sections are 4rem apart (3rem on phones).
- **Rows.** Lists inside a section (papers, projects, jobs, contact methods, articles) are rows separated by a 1px line, with about 1rem of space above and below. The first row sits directly under the section line with no line of its own. Paper rows leave a 9.5rem left column for the tag, so the tag sits beside the title; on phones the tag moves above it.
- **Tool entries.** A grid of columns at least 20rem wide, 2.25rem by 2.5rem apart, each entry opened by a 1px line. On the home page the tools, selected work and engineering entries are full-width ruled rows instead: name on the left (15rem), text beside it, links at the right end.
- **CV.** A side rail (title, record counts, download buttons, links, section list) that stays in view while the main column scrolls, and never grows taller than the window.
- **Breakpoints.** 992px: two-column layouts become one column and the navigation collapses. 768px: body text drops to 18px, tags move above titles, grids become one column.
- **Print.** The CV and articles print in black on white with the navigation, buttons and footer removed.

### Named Rules
**The One Band Rule.** Every page has exactly one navy band, directly under the navigation, and it carries the page's name. Navy is not used as a section background anywhere else on the sheet.

**The Label Column Rule.** A section's heading lives in the left column and its facts on the right. Introductory sentences about the page belong in the band, not above the first section.

## Elevation & Depth

The site is flat. Structure comes from lines and from the contrast between the navy band and the white sheet, never from shadows or layered surfaces.

### Named Rules
**The Flat Sheet Rule.** Content on the sheet has no shadow. If something needs separating, give it a line.

## Shapes

Every corner is square (0 radius): buttons, tags, chips, inputs, callouts, page numbers, the menu button.

Lines come in three weights, each with one meaning:
- **2px ink** opens a section, and outlines buttons and tags.
- **1px strong rule** (#8fa5bb) separates rows in a list.
- **1px rule** (#cbd9e6) is a light divider inside an entry or around a chip or callout.
- A **4px sky** line under a navigation link marks the current page.

Content is never enclosed in a box; only small controls (buttons, tags, chips, inputs) and callouts have a border on all sides.

## Components

### Navigation
A white bar with a 1px rule beneath it, the logo at 3.6rem tall on the left and seven links on the right in the condensed face (500, 1.25rem), 2rem apart. Hovering a link turns it navy with a 4px light underline; the current page has a 4px sky underline. Below 992px the links collapse behind a square menu button with a 2px ink border and stack as full-width rows.

### The Band
The signature component. Navy (#083868) field, white page name at display size, one line beneath it in Band Soft. The right-hand column holds a short note in Band Soft with white links, or on the home page the record table. The band may carry up to two buttons.

### Record Table
A two-column table on the home band: the label on the left in Band Soft at regular weight, the figure on the right in white at 600, 1.1875rem, with a faint 1px line above each row and below the last. The CV rail repeats the same counts as ruled rows on white.

### Buttons
Square, condensed face at 600 and 1.125rem, 2px border, padding 0.7rem by 1.3rem (small: the same text size, 0.5rem by 0.95rem). Colours change over 0.15s on hover; nothing else moves.
- **Primary:** navy fill, white text; hover Deep Navy.
- **Outline:** white fill, navy border and text; hover Pale Sky fill.
- **On the band:** sky fill with Deep Navy text (hover white), and a white-outlined version (hover white fill).
- **Disabled:** 55% opacity.
- **Focus:** a 3px outline set 3px away, navy on the sheet and sky on the band and footer.

### Tags
Small square labels in the condensed face (600, 1rem), padding 0.22rem by 0.55rem, 2px border. Three kinds: sky fill with Deep Navy text (papers, article categories), white with a navy outline (presentations, reviews, tool status), and solid navy with white text (patents). In lists the tag sits in the left column beside the title.

### Chips
Topic and skill words: Tint fill, 1px rule border, ink text at 1rem, padding 0.2rem by 0.6rem. Not clickable.

### Rows
Paper rows, timeline rows (projects, jobs, education), contact methods and article entries are all the same idea: a 1px Strong Rule above, about 1rem to 1.5rem of padding, the title in 600 weight, supporting text in Soft Ink. On timeline rows the period sits under the title in the condensed face, navy, at 1.125rem. The owner's name in an author list has a Pale Sky highlight.

### Tool Entry
A 1px Strong Rule above, the tool name in the condensed face at 1.45rem, a description, a small Soft Ink line naming the data sources, then a light rule and two text links ("Open", "Code").

### Inputs
White, 2px Strong Rule border, square, 1.125rem text, padding 0.6rem by 0.8rem. Focus: navy border with a 3px sky outline. A field that failed validation gets an Error Red border. Labels are in the condensed face at 600.

### Links
Navy-blue text with a 1px underline. On hover the text darkens and the underline becomes a 3px sky line. Links on the band and in the footer are white.

### Callout
A Tint box with a 1px rule border and 1rem by 1.2rem padding, for a short side note.

### Pagination
Square page numbers with a 2px navy border; the current page is solid navy; hover is Pale Sky.

### Footer
Deep Navy, left-aligned, 1rem text in Band Soft with white links that turn sky on hover.

## Do's and Don'ts

### Do:
- **Do** use only Logo Navy (#083868), Logo Sky (#35c0ed) and shades of them for anything new.
- **Do** open every page with one navy band that carries the page name, and put the page's introduction inside it.
- **Do** start each section with a 2px ink line and put its heading in the 15rem left column at 992px and wider.
- **Do** separate rows with a 1px line (#8fa5bb) rather than putting them in boxes.
- **Do** keep every corner square.
- **Do** set reading text in Hanken Grotesk at 19px on desktop and 18px on phones, and keep paragraphs to about 70 characters wide.
- **Do** set titles, labels, buttons and navigation in Barlow Semi Condensed at 500 or 600.
- **Do** use tabular figures for any column of numbers, dates or counts.
- **Do** keep a visible 3px focus outline on every link, button and field.
- **Do** make secondary text quieter with Soft Ink (#43546b), keeping it at 1rem or larger.

### Don't:
- **Don't** introduce a colour that is not navy, sky or a shade of one; the contact form's error red and success green are the only exception.
- **Don't** build a centred hero with small grey text.
- **Don't** make a page look like a startup landing page or a generic template, and don't decorate it.
- **Don't** round corners, add shadows to content, or use gradients.
- **Don't** use navy as a background for a section on the sheet; the band and the footer are the only navy fields.
- **Don't** fill large areas with sky; it is for marks, tags and hover underlines.
- **Don't** set any text smaller than 1rem.
- **Don't** add animation; the only movement is a 0.15s colour change on buttons.
