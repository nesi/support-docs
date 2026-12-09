---
title: Create a New Page
search:
  exclude: true
---

**[CLICK TO VIEW THIS PAGE RENDERED IN MKDOCS](https://nesi.github.io/support-docs/NEWPAGE/)**{ .hidden }

!!! prerequisite "See also"
    - To learn how you can contribute, [see CONTRIBUTING](CONTRIBUTING.md).
    - For examples of markdown use, [see FORMAT](FORMAT.md).
    - For what to write, and whether to write it, [see PRINCIPLES](PRINCIPLES.md).

This page details how to create a new article or category in the documentation.

## In GitHub

1. Open parent category (folder)
    Navigate to the directory where you want to make a new page.

2. Create new file by clicking _Add File_, _Create New File_.

    ![alt text](assets/images/addfile_github.png).

3. Enter your new file name.
    Remember to use safe file names, no funky characters and use `_` instead of spaces.
    See [Article/Category Naming](#articlecategory-naming) for more info.

4. Add metadata header.
    Should at minimum contain.

    ```yml
    ---
    created_at: 
    description: "Will be used to generate page preview. Should not contain keywords not in the body of article."
    tags:
    - canonical_tag
    ---
    ```

5. Write rest of page.
    Rembember headers start at H2 (`##H2`). For more information see [FORMAT.md](FORMAT.md#headers)

6. Click `commit changes`.
    If this is a draft page, and you plan to come back to work on it, you will want to give it a descriptive branch name.
    ![Commit](assets/images/example_pr_github.png).

    See [CONTRIBUTING](CONTRIBUTING.md#making-a-merge-request)

7. Merge pull request in order to _publish_ change.

## In Codespace

1. Open parent category (folder)
    Navigate to the directory where you want to make a new page.

2. Click the _new file_ button.

3. Enter your new file name.
    Remember to use safe file names, no funky characters and use `_` instead of spaces.
    See [Article/Category Naming](#articlecategory-naming) for more info.

4. Prefill with template (optional)
    <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>p</kbd>, `fill file with snippet`, 'Template New Page'.
    See [CONTRIBUTING](CONTRIBUTING.md#command-palette).

5. Write Article.
    Remember, you can add elements and autocomplete using <kbd>ctrl</kbd> + <kbd>space</kbd>.
    See [CONTRIBUTING](CONTRIBUTING.md#snippets)

6. Check problems (optional)
    Open the `PROBLEMS` tab in the bottom panel.

## Article/Category Location

Public facing articles are found in the `docs` folder:

- Any directory will be a **category**.
- Any markdown file, i.e. a text file ending with the `.md` extension, inside will be rendered as an **article**.
- A directory containing a `index.md` file, will be a **category-article**.
  (clicking on will take to the rendered markdown in `index.md`, any other markdown in the directory will be nested articles.)

!!! tip "Categories-Articles"
    When making an category-article, make sure you set `title:` in the frontmatter of the `index.md` file, as otherwise the page title will be 'Index'.

    Ideally, the page title should be the same as the category, to avoid confusion.

!!! warning "Use category-articles sparingly"
    Only make a category-article when the category has too many children to browse in the nav,
    for example [Supported Applications](Software/Available_Applications/index.md).

    The nav shows the `index.md` as the category's label, not as one of its children.
    Readers who open the category with the arrow never see it, and nothing marks the label as a page of its own.

    If any other category needs an overview, make it an ordinary article, list it first in the category's `.pages.yml`,
    and give it a descriptive title, for example [Data Transfer Overview](Data_Transfer/Data_Transfer_Overview.md).
    Small categories often don't need one.

    This follows NN/g's advice against [split buttons in navigation menus](https://www.nngroup.com/articles/split-buttons-navigation/),
    and Baymard's usability testing, where people [didn't tap category headers](https://baymard.com/blog/mobile-main-nav-view-all)
    to reach the broader page.

![Documentation Structure](assets/images/doc_struct.png)

## Article/Category Naming

By default, the filename will be use as title of the article/category.

Try to keep your title short enough that it does not 'wrap' (become more than one line) in the nav.
The meta check warns when a title is over 28 characters, but this will vary depending on the letters being used.

Use [Title Case](https://apastyle.apa.org/style-grammar-guidelines/capitalization/title-case), pretty much every word should be capitalised except for the little ones.

!!! tip "File Name hygiene"
    Regular 'snake_case' naming conventions should be used for articles/categories, i.e. no non-alphanumeric characters (except `_` and `-`).

    When converting from filename, to title, spaces will replace `_` and the first letter of the first word will be capitalised (if it wasn't already), e.g. `My_Nice_and_Tidy_Filename.md` becomes `My Nice and Tidy Filename`

In the case of an articles (including category-articles), this title can be overridden by setting one in the page [front-matter using the 'title' keyword](#article-metadata).
If you need to rename a regular category (one without an `index.md`), this can be done in the
[`.pages.yml` file](#articlecategory-order).

## Renaming, Moving, or Deleting Pages

Renaming or moving a page changes its URL. Deleting one removes it. In every case, any existing link (bookmarks, other pages, external sites, app menus) will break and land on a generic page instead.

Whenever you rename, move, or delete a page, add a redirect in [`docs/redirect_map.yml`](redirect_map.yml) so old URLs keep working. One line per page, paths relative to `docs/`, keep the `.md` extension:

```yml
old/Path/To/Page.md: new/Path/To/Page.md
```

For a moved directory, add a line for each page it contained (including `index.md`). For a deleted page, point the old path at the closest surviving page.

!!! tip
    The redirect key is the _old_ path and must match a URL that people actually used. Check the source of any menu or external link before assuming the slug.

## Article/Category Order

By default articles will be ordered alphabetically.

Order can be set manually with the use of a `.pages.yml` file, this file determines the ordering of all of it's sibling articles and categories.

The `.pages.yml` might looks like this:

```yml
---
nav: 
  - Introduction.md
  - Next_Steps.md
  - "*"
```

`*` will be replaced by all other pages, in the default order.

!!! warning
    Try to include `"*"`, so a page added later still appears in the nav even if nobody lists it.
    Only list the pages that need a fixed position, and let `"*"` add the rest.
    If every page needs a fixed position, leave the last one to `"*"`.

When being used to order _non-article categories_ you may overwrite the name in `.pages.yml`.

Don't use this method to set the names of articles or category-articles (use the `title` parameter in that pages meta).

```yml
nav:
- Getting_Started
- Māui-Mahuika (Differences) : Maui_Mahuika_Differences
- ZA̡͊͠͝LGΌ H̸̡̪̯ͨ͊̽̅̾̎Ȩ̬̩̾͛ͪ̈́̀́͘ ̶̧̨̱̹̭̯ͧ̾ͬC̷̙̲̝͖ͭ̏ͥͮ͟Oͮ͏̮̪̝͍M̲̖͊̒ͪͩͬ̚̚͜Ȇ̴̟̟͙̞ͩ͌͝S̨̥̫͎̭ͯ̿̔̀ͅ : Using_regex_to_parse_html
- "*"

```

For full description of `.pages.yml` use, see the
[awesome-nav plugin](https://lukasgeiter.github.io/mkdocs-awesome-nav/).

## Article Metadata

Article metadata (or 'front-matter') is `yaml` format at the top of the markdown file between two `---`.
This content is not rendered but will inform how the article will be shown.

Here is an example of metadata header:

```yml
---
created_at: '2021-08-25T02:05:42Z'
tags:
- profiling
title: VTune
description: VTune is a tool that allows you to quickly identify where most of the execution time of a program is spent.
vote_count: 1
vote_sum: -1
zendesk_article_id: 4405523725583
zendesk_section_id: 360000278935
search:
  boost: 2
hide:
  - toc
  - nav
---
```

The following sections detail the most usual entries.

### MkDocs Parameters

| Parameter | Usage | Allowed Values | Example |
| - | - | - | - |
| `title`  | article title. | str | `title: My Title` |
| `created_at` | When article was created. Currently not shown in rendered page, but should still be filled in as it can be useful info. : `yyyy-MM-dd`, `yyyy-MM-ddThh:mm:ssZ` | `created_at: 2024-01-01` |

### Material Theme Parameters

| Parameter | Usage | Allowed Values | Example |
| - | - | - | - |
| `description` | Used for internal and external search indexing. This will appear as the page preview when searching in Google. Try not to include words and information here that is not in the body of the article. | string | `description: A short summary.` |
| `icon`        | Page icon.                                                    | Path |  |
| `status`      | Will display a symbol on nav                                  | `new`, `deprecated` or `tutorial` | |
| `hide`        | Used to turn off features (e.g. table of content)             | [`tags` `toc` `nav`]| |
| `tags`        | Used for internal and external search indexing. Must be canonical keys from [`docs/assets/tags.yml`](assets/tags.yml). See [Tags](#tags). | String[] | `tags: [ slurm, containers ]` |
| `search: exclude` | Used to exclude page from internal search                 | Bool | `search: exclude: True`|
| `search: boost` | Used to increase or decrease weight in internal search      | Float | `search: boost: 0.1` to lower weight,  `search: boost: 10` to raise weight |
| `no_module: true` | Will disable linter warnings if corresponding module data is not found (applications pages only) | Bool | `True` `False` |

A good description/tags improve RAG retrieval for the whole page.

### Tags

Tags come from a fixed vocabulary in [`docs/assets/tags.yml`](assets/tags.yml).
Each tag has a canonical key (used in front matter), a `display` label (shown on the site) and a list of `aliases`.
Tags are used for search, the [tag index](tags.md) and the `pages_with_tag()` macro.
On pages under `Software/Available_Applications/`, tags also become the application's domains, which are the filter options on the Supported Applications page.

Run `python3 list_tags.py` to see which tags are in use and how often.

#### Tagging a Page

- Use 1 to 5 tags; 2 or 3 is usual. The meta check warns outside this range.
- Use canonical keys only (`python`, not `Python` or `conda`). Aliases are accepted for old pages, but the meta check will ask you to replace them.
- Start with the tags on sibling pages in the same folder.
- Choose from each of these that applies, and skip the rest:
    - **Topic**: the part of the platform the page is about (`slurm`, `storage`, `file_transfer`, `access`, `gpu`, ...).
    - **Research domain**: only if the page is specific to a field (`chemistry`, `biology`, `earth_science`, ...). Application pages usually have one.
    - **Content type**: `tutorial`, `troubleshooting`, `announcement` or `release_notes`, if the page is one.
- Do not use the retired tags listed at the bottom of `tags.yml`.
- Do not use a tag that is not in `tags.yml`. If nothing fits, use the closest tag and propose a change to the vocabulary.

#### Changing the Vocabulary

Prefer adding an alias to an existing tag over adding a new tag.
Specific tools, commands, products and spellings (for example `globus`, `tmux`, `apptainer`) are aliases, not tags.

A new tag should:

- apply to at least 3 pages,
- be a topic, research domain or content type that a reader would browse by, and not overlap an existing tag,
- not be too generic (`general`, `hpc`, `tips`) or too specific (a single command). These are the reasons past tags were retired.

```yml
new_tag:                          # snake_case key, used in front matter
  display: New Tag                # Title Case label shown on the site
  aliases: [new tag, other name]  # lower case unless a proper noun
```

- An alias must belong to only one tag. `compile_tags.py` warns if an alias is listed under more than one.
- Renaming or removing a tag, or moving an alias to a different tag, changes every page that uses it.
  Update those pages in the same change (`python3 normalize_tags.py --dry-run` shows what it would rewrite).
- Retired tags are listed as comments at the bottom of `tags.yml` with the reason, so they are not added again.

### Zendesk Imported

The following fields were imported from Zendesk Page:

- `vote_count`
- `vote_sum`
- `zendesk_article_id`
- `zendesk_section_id`

`zendesk_article_id` and `zendesk_section_id` serve no purpose and can be deleted.
`vote_count` and `vote_sum` are useful for determining past popularity of a page, but will become less useful with time.

## Page Status

### Deprecated

If you believe a page has out of date information, you may git it the `deprecated` status in the meta. e.g.

```yaml
status: deprecated
```

This will show a little trash symbol next to the page title in the nav, and will add a warning admonition to the start of the page.

### New

If you want to draw attention to a page (for any reason), you may give it the `new` status in the meta. e.g.

```yaml
status: new
```

This will show a little exclamation mark next to the page title in the nav.
Remove it eventually (60 days approx).

### Tutorial

Indicates a tutorial page.

```yaml
status: tutorial
```

Will add a tutorial banner to the top of the page, and a hat icon next to page title in nav.

## Tutorial Page

There are a couple of extra things you should try to include in a tutorial page.

### Time

Right at the top try to include a time block.

```md
!!! time "30 Minutes"
```

!!! time "30 Minutes"

### Objectives

Then include an 'objectives' admonition.

```md
!!! objectives
    - learning goal one.
    - learning goal two.
    - learning goal three.
```

!!! objectives
    - learning goal one.
    - learning goal two.
    - learning goal three.

This helps set expectations and allows people to determine if this lesson is relevant to them.

### Prerequisites

A 'prerequisite' admonition, to point to the previous lesson.

```md
!!! prerequisite
    - [Link to Previous Page](CONTRIBUTING.md)
```

!!! prerequisite
    - [Link to Previous Page](FORMAT.md)

### Quiz

Try to have one quiz per learning objective.

Every question in a tutorial is a quiz, inside a collapsible `question` admonition.
The admonition's title is the quiz's title. Don't use a separate `question` admonition with a "Solution" block:
put the explanation in the answer feedback (`>` lines) or in the text after the answers.

````md
??? question "Quiz title"
    <quiz>
    Question goes here.

    ```out
    Can include code blocks and pictures.
    ```

    Answers are in the form of a checkbox list.

    - [ ] A Wrong Answer
    > Feedback shown when this answer is picked.
    - [ ] Another Wrong Answer
    - [X] The Correct Answer
    - [ ] Can be multiple correct answers.

    This text will show after giving an answer (correct or incorrect unfortunately)
    </quiz>
````

For a hands-on exercise, put the steps in the admonition before the `<quiz>`,
and ask about what the reader should have seen.

[Macros](MACROS.md) and variables are not filled in inside a `<quiz>`.
Put anything that uses them in the admonition, before or after the `<quiz>`.

### Keypoints

Second to last is a keypoints admonition.

```md
!!! keypoints
    - learning goal one.
    - learning goal two.
    - learning goal three.
```

!!! keypoints
    - learning goal one.
    - learning goal two.
    - learning goal three.

This should be a short summary of the key topics covered,
and answer the 'questions' posed in the objectives.

### Next

Finally a `postrequisite` admonition pointing to the next page.

!!! postrequisite
    [Next Page](NEWPAGE.md)

### Rule of Three

Repeat things three + times (objective, lesson, quiz, keypoints).

## Announcements

Use an announcement for anything only true for a short time, such as an outage or a change to the platform.

### Announcement Page

1. Create the page in `docs/Announcements/`, with the `announcement` tag and a dated, specific title.
2. Add it to the `nav` list in `docs/Announcements/.pages.yml`.
   That file has no `"*"`, so a page left out of the list is built but does not appear in the nav.
3. Once the announcement is over, remove it from the `nav` list. Keep the page itself, as other pages and emails may link to it.

### Site Banner

For important announcements, add a banner to the top of every page.
The banner is set in the `announce` block of [`overrides/main.html`](https://github.com/nesi/support-docs/blob/main/overrides/main.html):

```html
{% raw %}{% block announce %}
    REANNZ HPC platform migration dates confirmed: 7-14 January 2027.
    <a href="{{ 'Announcements/HPC_Platform_Migration/' | url }}">Details</a>.
{% endblock %}{% endraw %}
```

- Keep it to one sentence and a link to the announcement page.
- Write the link as the page's URL path piped through `url`, as above, so it works on the preview site as well as on the live site.
- Readers can close the banner. Changing the text shows it again to everyone who closed it.
- Only one banner can show at a time.
- Delete the whole block once the announcement is over.

Template changes are not picked up by the live preview, so restart `mkdocs serve` to see the banner.

## Accessibility Standards

- [NZ spec](https://www.digital.govt.nz/standards-and-guidance/nz-government-web-standards/web-accessibility-standard-1-1/)
- [WCAG spec](https://www.w3.org/TR/WCAG21/)
