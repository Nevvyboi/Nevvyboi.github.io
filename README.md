# nevvyboi.github.io

One page, hand written. No frameworks, no fonts loaded, no analytics, zero
external requests. The hero is a live risk-coverage curve drawn from a real run
of the defect inspector, not a screenshot of one.

## Adding the next case study

Every project in the Work section has the same four parts, and the order of the
list is rank order: strongest first, least finished last.

```html
<div class="item">
  <div>
    <h3>Project name</h3>
    <p class="what">Two or three lines. What it is and what it is built from.</p>
    <span class="tag">one measured fact, lowercase</span>
  </div>
  <p class="limit"><b>The limitation, as a full sentence, in bold.</b> Then two
    or three lines saying why it is a real limit and why I am reporting it
    rather than the headline.</p>
</div>
```

The rule that keeps the list honest: **if I cannot state what it fails at, it
does not go on the site.** That has kept two projects off so far.

## The queue

| Next | What unblocks it |
|---|---|
| **Trust-aware defect inspector, public repository** | The CSO7015 submission being marked. The number is already on the front page; the code is not, and until it is, that case asks a stranger to take my word for it. |
| Citation auditor, recorded run in its host | Nothing. Outstanding work. |
| World models specification | Same marking constraint as the inspector. |

## The reminder

`.github/workflows/next-case-study.yml` opens an issue on 1 February, May,
August and November, and skips if the last one is still open. Run it now with
**Actions → Next case study → Run workflow** to see what it produces.
