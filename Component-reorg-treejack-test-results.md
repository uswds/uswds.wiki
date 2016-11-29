Here is a comparison of the task success rates in the [first] and [second] tests:

<table>
  <tr>
    <th align="left">Where would you find/change/learn about...</th>
    <th align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75462#/t/analysisTools/taskResults">First</a></th>
    <th align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643#/t/analysisTools/taskResults">Second</a></th>
    <th align="left">Change</th>
  </tr>

  <tr>
    <th align="left">available typeface options</th>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75462/tasks/605090/pietree/usagov">5</a></td>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643/tasks/606175/pietree/usagov">8</a></td>
    <td align="left">+3</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      The only task that we dramatically improved was helping people find the typeface options. It looks like this a lot to do with removing the <code>src</code> directory nesting and placing <code>fonts</code> at the root, but I also have a hunch that the <code>assets</code> directory name is loaded for some users.
    </td>
  </tr>

  <tr>
    <th align="left">color settings to match your products branding</th>
    <td align="left"><a href="">4</a></td>
    <td align="left"><a href="">3</a></td>
    <td align="left">-1</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      People had a slightly harder time finding the color settings in the second test than the first. This genuinely surprised me because I specifically tried to address the poor performance of the <code>abstract</code> directory by renaming it to <code>settings</code>
    </td>
  </tr>

  <tr>
    <th align="left">code for the login or submit UI element</th>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75462/tasks/605093/pietree/usagov">2</a></td>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643/tasks/606177/pietree/usagov">3</a></td>
    <td align="left">-3</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      The overall score of the date input "behavior" (in retrospect, a poor choice of wording) dropped by half from the first test to the second. As with the accordion test, the problem here appears to be the introduction of the <code>patterns</code> directory, which is where I thought the various form configurations should live because they're not <i>technically</i> components.
    </td>
  </tr>

  <tr>
    <th align="left">code that controls the display of accordions</th>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75462/tasks/605094/pietree/usagov">9</a></td>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643/tasks/606178/pietree/usagov">7</a></td>
    <td align="left">-2</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      The accordion test did **really well** the first time, and slightly poorer the second. The confounding factor here appears to be the introduction of <code>examples</code> and <code>patterns</code> directories, and some confusion around what the accordion <i>is</i>, exactly—or maybe, more generally, what distinguishes a "component" from a "pattern".
    </td>
  </tr>

  <tr>
    <th align="left">code that controls the behavior of the date input form</th>
    <td align="left"><a href="">6</a></td>
    <td align="left"><a href="">3</a></td>
    <td align="left">-3</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      The overall score of the date input "behavior" (in retrospect, a poor choice of wording) dropped by half from the first test to the second. As with the accordion test, the problem here appears to be the introduction of the <code>patterns</code> directory, which is where I thought the form guidance should belong because it's not <i>technically</i> a component. This was the task that took participants the longest: between 10 and 30 seconds, nearly 21 on average.
    </td>
  </tr>

  <tr>
    <th align="left">display settings for general look and feel</th>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75462/tasks/605097/pietree/usagov">1</a></td>
    <td align="left">&mdash;</td>
    <td align="left">&mdash;</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      Participants went all over the map on this one. Maybe the question was too vaguely worded, or maybe our file structure just doesn't answer it well; either way, it's a serious problem.
    </td>
  </tr>

  <tr>
    <th align="left">which parts of USWDS can be customized</th>
    <td align="left">&mdash;</td>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643/tasks/606180/pietree/usagov">2</a></td>
    <td align="left">&mdash;</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      Participants were similarly confounded by this question, and veered off into almost every path searching for the answer. Interestingly, nearly half the participants (17 of 39) descended into <code>settings<code> and then backed out after seeing what was in there.
    </td>
  </tr>

  <tr>
    <th align="left">files that show you how to use USWDS on your project</th>
    <td align="left">&mdash;</td>
    <td align="left"><a href="https://www.optimalworkshop.com/a/usagov/treejack/results/75643/tasks/606236/pietree/usagov">5</a></td>
    <td align="left">&mdash;</td>
  </tr>
  <tr>
    <td align="left" colspan="4">
      There's not a lot to point out here other than that we assumed <code>examples</code> would be an dead giveaway, but nearly 20% of participants went straight to the <code>README.md</code> rather than bothering to look anywhere else.
    </td>
  </tr>

</table>

### Takeaways
* People appear to find "things" (of certain kinds, anyway; more on that below) more easily when they are on display right at the root level.
* Conversely, the more we categorized components by nesting them in directories with similar types of things, the harder they were to find.
* We should consider taking a cue from [Material Design Lite's](http://getmdl.io/) decidedly [flat directory structure](https://github.com/google/material-design-lite/tree/mdl-1.x/src), in which the <code>src</code> directory contains a single directory for each component, rather than attempting to further categorize them in any way.

### What didn't work
For me, the hardest thing to grapple with is a lack of data for the existing directory structure. Without this, it's hard to really know whether these new trees are any better than what we have now. If I were to do this again, I would run the first test with the existing structure, and recruit a set of participants willing to test multiple trees (preferably, in a random order).

The other thing that we should've been more careful about was rewriting the "General display settings" task in the second test. The first tree tested abysmally (see: "abstract" above), but we didn't validate the same question in the second; instead, we repurposed that task to see whether users were able to figure out which parts could be "customized" (same thing in theory, but completely different language), then added a new task to determine whether people could find the usage instructions. The repurposed task tested only _barely_ better (a score of 2 overall, as opposed to 1), but the usage instructions tested reasonably well at 5 overall.

[first]: https://www.optimalworkshop.com/a/usagov/treejack/results/75462#/t/analysisTools/taskResults
[second]: https://www.optimalworkshop.com/a/usagov/treejack/results/75643#/t/analysisTools/taskResults
