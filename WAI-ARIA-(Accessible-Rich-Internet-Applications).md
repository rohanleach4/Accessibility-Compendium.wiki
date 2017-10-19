Simply put, Aria is a widely supported, accessibility supplement for browsers. It can be made to be ‘safe’ to allow it to degrade gracefully or encourage users to upgrade.
This has less of an impact on designers, but developers should commit to implementing it into their codebase from the very start of the project. 
Initially WAI-ARIA can seem daunting, but like everything else, it becomes easier with time.

_Visit this pages Wiki for examples._

_hints and tips_ <br />
_The trick is not to repeat yourself. If your markup features a <button> there is no need to add a role=”button”.  Semantics do the job, however <nav role=”navigation”> is said to pay dividends as it doesn't rely on an abbreviation._

## WCAG 2.0 Conformance Levels (A-AA-AAA)

WCAG 2.0 is divided into three conformance levels: A-AA-AAA
A should be described the absolute minimum, AAA it what you should desire.

Level A should have little impact on the design practice, AAA on the other hand will have.
The AAA Conformation Level can be described as the stickiest and most awkward of all the elements of accessibility. Consideration have to be made at the design level as colour and style will have a significant impact on obtaining AAA.

### Opinion
Simply put, AAA is a ruddy nightmare to satisfy.
There are very few examples of a successful implementation of it on a commercially, but it isn’t something you shouldn’t aspire to.

> Conformance requirement #1 allows non-conforming pages to be included within the scope of conformance as long as they have a "conforming alternate version".
> #### ref: https://www.w3.org/TR/UNDERSTANDING-WCAG20/conformance.html#uc-conforming-alt-versions-head

WC3 mention creating alternate versions of the site that meet the criteria and in most instances, this could be the only feasible way to go, to satisfy the requirements of the client, the designer and the poor bewildered developer.

### Examples
#### aria-live
This is one of the more interesting parts of WAI-ARIA and can be used for updating dynamic content:
```html
Content should not be announced
<section aria-live="off">Content Here</section>

Content should be announced when the user is idle
<section aria-live="polite">Content Here</section>

Announce the content as soon as possible
<section aria-live="assertive">Content Here</section>

Interrupt the user and announce asap and override everything else
<section aria-live="rude">Content Here</section>
```
