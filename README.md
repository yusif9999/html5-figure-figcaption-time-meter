# HTML5 `<figure>`, `<figcaption>`, `<time>` & `<meter>`

A practice project that uses four HTML5 elements – **`<figure>`**, **`<figcaption>`**, **`<time>`** and **`<meter>`** – in a realistic page: the *My Learning* dashboard of a fictional online course platform called **KodAkademi**.

Built with **HTML5 and CSS3 only** – no JavaScript, no Flexbox, no Grid.

---

## The Four Elements

### `<figure>` + `<figcaption>` – Course cover images

Each course card shows its cover image together with the instructor's name. `<figure>` groups the image with its caption, so browsers and screen readers know the two belong together.

```html
<figure>
    <img src="img/html-css.svg" alt="HTML5 and CSS3 Course">
    <figcaption>
        <i class="fa-solid fa-user"></i>
        Instructor: Mehmet Yılmaz
    </figcaption>
</figure>
```

### `<meter>` – Course progress

`<meter>` shows a value within a known range. With `low`, `high` and `optimum`, the browser colours the bar on its own: a course at 20% and a finished course at 100% get different colours without any extra CSS.

```html
<meter min="0" max="100" value="65" low="30" high="80" optimum="100"></meter>
<span>65% complete</span>
```

| Attribute | Value | Meaning |
|---|---|---|
| `min` / `max` | `0` / `100` | The range of the bar |
| `value` | `65` | The current progress |
| `low` / `high` | `30` / `80` | Below 30 is "low", above 80 is "high" |
| `optimum` | `100` | The best value is the top of the range |

> `<meter>` is for a **measurement** (disk usage, a score, a rating). For the progress of a task, `<progress>` is the more common choice – this project uses `<meter>` to practise its `low` / `high` / `optimum` attributes.

### `<time>` – Dates people and machines can read

Visitors read *"December 5, 2026"*; search engines and screen readers read the `datetime` value.

```html
Last accessed: <time datetime="2026-12-05">December 5, 2026</time>
```

`<time>` is used on the page for:

- the **last accessed** date of each course,
- the **completion** date of a finished course,
- the **due date** of each upcoming assignment.

The `datetime` value always uses the `YYYY-MM-DD` format.

---

## About the Page

| Section | What it shows |
|---|---|
| **Header** | Sticky header with navigation, active-page underline and a pure-CSS dropdown under *My Profile* |
| **Courses in Progress** | Three course cards – `figure`, `meter`, `time` – one of them marked as completed with a badge |
| **Upcoming Assignments** | A list numbered with a CSS counter; the overdue item is red and struck through |
| **Lecture Notes** | Two PDF lecture notes (open in a new tab) and a ZIP with assignment starter files |
| **Ask the Instructor** | A form with a course selector, a question field and focus states |

### Other HTML & CSS used

- Semantic layout: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `hgroup`
- Two-column layout with `float` and a `::after` clearfix
- `position: sticky`, `relative` and `absolute`
- Pseudo-classes (`:hover`, `:focus`, `:first-child`, `:last-child`, `:nth-child()`) and CSS counters
- `opacity`, `text-overflow: ellipsis`, `cursor: not-allowed`
- Native CSS nesting
- [Google Fonts – Inter](https://fonts.google.com/specimen/Inter) and [Font Awesome](https://fontawesome.com/) icons

---

## Project Structure

```
html5-figure-figcaption-time-meter/
├── index.html                  # The page
├── style.css                   # All styles
├── img/
│   ├── html-css.svg            # Course cover – HTML5 & CSS3
│   ├── javascript.svg          # Course cover – Modern JavaScript
│   └── git.svg                 # Course cover – Git and GitHub
└── notes/
    ├── week1-html-basics.pdf   # Lecture notes – Week 1
    ├── week2-css-selectors.pdf # Lecture notes – Week 2
    └── project-files.zip       # Starter files for the "Personal blog page" assignment
```

## Getting Started

```bash
git clone https://github.com/yusif9999/html5-figure-figcaption-time-meter.git
```

Then open `index.html` in any modern browser. There is no build step and nothing to install.
An internet connection is needed for the Inter font and the Font Awesome icons.

---

## Lessons Learned

| Problem | Cause | Fix |
|---|---|---|
| A small gap between `<img>` and `<figcaption>` | Images are `inline` and sit on the text baseline, leaving room for letter descenders | `display: block` on the image |
| Scrollbars inside the header when the dropdown opened | `overflow: auto` was used to clear the floats | Removed it and used a clearfix |
| The dropdown closed before the mouse reached it | A few pixels of gap between the menu item and the dropdown | `top: 100%` instead of a fixed pixel value |
| The dropdown jumped 3px on hover | The bottom border was only added on `:hover`, changing the item's height | Transparent border by default, only the colour changes on hover |
| The counter number was struck through too | `::before` is inline and inherits `text-decoration` | `display: inline-block` on `::before` |
| `margin-top` on the form had no effect | The container before it only held floats, so its height was 0 | Clearfix on that container |

## Roadmap

- [ ] Responsive layout with media queries for tablets and phones
- [ ] File icons with attribute selectors (`a[href$=".pdf"]`, `a[href$=".zip"]`) instead of icon tags in the HTML
- [ ] A single `<h1>` for the page title
- [ ] Form controls that inherit the page font (`font-family: inherit`)
- [ ] Remove the remaining `!important` declarations
- [ ] Rebuild the layout with Flexbox

---

*KodAkademi, its instructors and courses are fictional and were created for practice purposes only.*
