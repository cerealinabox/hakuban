# hakuban
Workflow development tool for designers and software engineers

# 3 in 1 workflow builder

Turn a task analysis into a workflow, see the information each step needs and hands on, and get user stories, requirements and a function–feature table written from it. Everything stays linked: change a step in any view and the others follow.

It is one HTML file. There is nothing to install and no server. The tool opens empty for every visitor, with no project built in. What a person enters is kept in their own browser and nothing is uploaded.

## What it does

| You want to | Where |
| --- | --- |
| Build a workflow from a task analysis | **Import** (paste rows from a spreadsheet, or an outline), or type steps in **Task analysis** |
| See what each step needs, what it synthesizes and what it hands off | **Workflow** (information flow, or swimlanes by role) and **Information** (register and matrix) |
| Get user stories and requirements | **Stories & requirements** |
| Get a function–feature table | **Function–feature table** |
| Take the results elsewhere | **Export**: Excel workbook, printable report, Markdown, CSV, SVG or PNG diagram, project file |

## How the linking works

Each step is one record with three faces:

- a **workflow step**: who does what, with which information
- a **user story**: as a *role*, I want to *do the step*, so that *benefit*
- a **function**, grouped under one or more features

Because they are the same record, editing the role, the action or the benefit in any tab changes all three. Adding a story or a function adds a step. Deleting any one of the three deletes the other two, and Undo brings them back.

Requirements are written from the step:

| Requirement | One for each |
| --- | --- |
| Functional | step |
| Information | piece of information the step needs |
| Capture | piece of information the step synthesizes |
| Handoff | time information passes to a different role |

You can reword any requirement. Your wording is kept, and if the step changes later the requirement is flagged so you can review it. You can also leave a requirement out of the exports, or add your own.

IDs (`US-001`, `REQ-001`, `FN-001`) stay with their step when you move or insert steps, so references in other documents stay valid. To put them back in workflow order, open the menu, choose *Wording, IDs and roles*, and select *Renumber in workflow order*.

## Checks

The tool traces every piece of information to where it comes from and where it goes. It flags:

- information a step needs that no step produces and that has no outside source
- information needed before the step that produces it
- outputs that no later step uses
- handovers between roles that pass on no information
- steps with no role, and stories with no benefit

## Importing a task analysis

### From a spreadsheet

Copy the rows in Excel, Google Sheets or a Word table and paste them into **Import**. The tool reads the header row and proposes what each column holds; you can correct it before building. Recognised columns:

| Column | Holds |
| --- | --- |
| Task | the higher-level task the step belongs to (merged or blank cells continue the task above) |
| Step | what the person does, verb first |
| Who | the role |
| Information needed | one or more items, separated by semicolons or line breaks |
| Information synthesized | one or more items |
| So that | why the step matters |
| Then | `End`, a step number, or `condition: step number` for a branch |
| Step number | `1`, `1.1`, `1.2` … Used to build tasks when there is no Task column |
| Notes | anything else |

Write `Item (from Source)` for information that starts outside the workflow, and `Item (to Destination)` for information that leaves it.

### As an outline

The format, shown with a made-up example:

```
# Prepare
Check the kit @Technician
  needs: Kit list (from Stores); Expiry dates (from Stores)
  makes: Kit status
  so that: the kit is safe to use
Calibrate the sensor @Technician
  needs: Kit status; Calibration procedure (from Manual)
  makes: Calibration record
  branch: If calibration fails -> Check the kit

# Run
Start the test @Operator
  needs: Calibration record
  makes: Test log (to Quality system)
```

A line starting with `#` names a task. Each line under it is a step. Numbered lists (`1`, `1.1`, `1.2`) and indented bullet lists work too. **Export → Outline** writes a project in this format, so it can be edited as text and imported again.

## Putting it on GitHub Pages

1. Create a repository on GitHub, for example `3-in-1-workflow-builder`. On a free account it has to be public for Pages to work.
2. Choose **Add file → Upload files** (a new, empty repository shows an *uploading an existing file* link instead), add `index.html` and `LICENSE`, and commit. If you chose the licence when you created the repository, GitHub has already added a `LICENSE` file with the same text; keep that one. This `README.md` is optional; the tool does not need it.
3. Open **Settings**, then **Pages** in the sidebar.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and select **Save**.
5. After a few minutes (it can take up to ten) the tool is live at `https://<your-username>.github.io/3-in-1-workflow-builder/`.

To update it later, upload a new `index.html` over the old one.

Each tab has its own address (`#task-analysis`, `#workflow`, `#information`, `#requirements`, `#functions`), so you can link straight to a view.

You can also open `index.html` from your computer, or put it on any other static host or an intranet.

## Where the data lives

- **Nothing is in the file.** `index.html` holds the tool only. No project, example or personal data is stored in it, so hosting it publishes none.
- **Each person's project stays in their own browser**, in its local storage, on the computer they are using. It is not sent anywhere, and visitors never see each other's projects.
- **Clear saved data**, in the menu, removes the project and the view settings from that browser. Clearing the browser's site data does the same.
- Use **Export → Project file** to keep a copy or to pass a project to a colleague, who opens it with **Import → Open a project file**.
- The page loads one thing from outside: the Atkinson Hyperlegible Next typeface from Google Fonts. To run with no outside requests at all, delete the three `<link>` lines near the top of `index.html` that mention `fonts.googleapis.com` and `fonts.gstatic.com`. The page then uses fonts already on the computer.

## Changing the tool

Everything is in `index.html`, with no build step.

- **Wording of stories and requirements**: change it in the tool (menu → *Wording, IDs and roles*). It is saved with the project.
- **Colours and fonts**: the block of `--name: value` lines at the top of the `<style>` section.
- **Logic** (how stories, requirements, checks and exports are produced): the first part of the `<script>` section, marked *core logic*. It does not touch the page, so it can be tested on its own.
- **Screens**: the rest of the script, in three parts marked *Interface, part 1 to 3*.

## Browser support

Built for current versions of Chrome, Edge, Firefox and Safari, and tested in Chrome. It works on a phone, though the tables are easier on a larger screen.

## Licence

Copyright (C) 2026 The 3 in 1 workflow builder authors

3 in 1 workflow builder is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, version 3 of the License only.

It is distributed in the hope that it will be useful, but without any warranty; without even the implied warranty of merchantability or fitness for a particular purpose. See the GNU General Public License for more details.

The full text of the licence is in the `LICENSE` file. You can also read it at <https://www.gnu.org/licenses/gpl-3.0.html>.

The licence is stated in four places:

| Place | What it holds |
| --- | --- |
| `LICENSE` | The full text of the GNU General Public License, version 3. Keep it in the repository beside `index.html`. |
| Top of `index.html` | The copyright line and the licence notice. They travel with the file when someone saves or copies the page, which the `LICENSE` file does not. |
| Top of the script inside `index.html` | The same notice for the code, between two licence tags that tools such as GNU LibreJS read. |
| Menu → **About and licence** | The copyright line, the licence, the absence of warranty and where to read the licence, for people using the tool. |

To change the name on the copyright line, search `index.html` for `The 3 in 1 workflow builder authors`. It appears three times (the two notices and the line shown in About), and once more in this README.

`index.html` is its own source code: the styles and the script are written out in it, unminified. The licence asks anyone who passes on a processed copy, such as a minified one, to make the readable source available with it.
