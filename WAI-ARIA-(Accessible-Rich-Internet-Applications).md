Simply put, Aria is a widely supported, accessibility supplement for browsers. It can be made to be ‘safe’ to allow it to degrade gracefully or encourage users to upgrade.
This has less of an impact on designers, but developers should commit to implementing it into their codebase from the very start of the project. 
Initially WAI-ARIA can seem daunting, but like everything else, it becomes easier with time.

_Visit this pages Wiki for examples._

_hints and tips_ <br />
_The trick is not to repeat yourself. If your markup features a <button> there is no need to add a role=”button”.  Semantics do the job, however <nav role=”navigation”> is said to pay dividends as it doesn't rely on an abbreviation._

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
#### Input/Text fields
```html
<b>Required input field:</b>
<input type="text" name="name" id="name" aria-required="true">

<b>The above example with more embellishment with _role_, _aria-labelledby_ 
and _aria-describedby_ added:</b>
<div class="text">
    <label id="nameLabel" 
           for="name">Your Name:
    </label>
    <input type="text" 
           id="name" 
           name="name"
           aria-labelledby="nameLabel"
           aria-describedby="ariaDescribed"
           aria-required="true" />
    <div id="ariaDescribed" 
         class="tooltip"
         role="tooltip"
         aria-hidden="true">Please supply your name
    </div>
</div>
```