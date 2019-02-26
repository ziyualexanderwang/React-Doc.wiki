Purpose of this page - to document which selectors are banned, and why.

### Why?

In an early version of the HTML platform we were getting platform-wide IE11 CSS errors around hover states, which made the platform very laggy. It looked like the browser was failing to apply the CSS properly, especially with pseudo states. 

We found that a variety of selectors were, in combination, contributing to the failure. No individual selector was at fault, but by removing selectors with the highest computational overheads we could improve the situation. 

So - these selectors aren't absolutely banned, but you need a pretty good reason to use them.

Also worth mentioning, it was at this point that we created the IE-only version of the CSS, which has had the `:active` pseudo selectors removed - this was also part of the problem.

### The shit list

- `*` - too many positives
- `:not` - ditto
- right-hand-side generic tags, i.e. `.foo span` - ditto, but also because they're too generic to maintain
- `:first-of-type`, `:last-of-type`, `:nth-child`, all enumerating selectors - too much for the browser to calculate

As CSS matches from the right, these selectors are worst when they are on the far right hand side, i.e. the first selector to be matched. 

If you must use them, qualifying them on the right hand side as much as possible will reduce the burden on the browser. For example, `:not(.bar).foo` is much better than `.foo:not(.bar)` - in the former the `.foo` is read and matched first, so the `:not(...)` there is much more performant - it is only matched against the instances of `.foo` already found. In the latter, all DOM elements that aren't `.bar` are matched before `.foo` is tested for, which IE has issues with.

### More IE11 crap

This final one is rather specific, but it caused us a fair amount of pain so is probably worth documenting.

- `display: flex` + `position: relative` + being a top level drag source element - this will make IE very slow. Use `position: absolute` instead.