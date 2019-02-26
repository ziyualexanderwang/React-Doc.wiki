Given the size and complexity of the platform, repaints & reflows give us a big performance hit. This page is to keep everyone up to date with best practices and gotchas, and any specific strategies we use.

Half-decent **overview**: 
https://www.sitepoint.com/10-ways-minimize-reflows-improve-performance/

Key points
 - Avoid inline styles
 - Minimize the number of CSS rules and avoid complex selectors
 - Reduce DOM depth 
 - Modify classes as close to the updated element as possible

Comprehensive list of **js methods & properties** that cause repaint or reflow, ie to be handled carefully:
https://gist.github.com/paulirish/5d52fb081b3570c81e3a

Key points here - 
 - `for` loops that force layout & change the DOM are the worst, avoid them.
 - Use DevTools Timeline to see where this happens. You may be surprised to see how often your app code and library code hits this.
 - Batch your writes & reads to the DOM (via FastDOM or a virtual DOM implementation). Read your metrics at the begininng of the frame (very very start of rAF, scroll handler, etc), when the numbers are still identical to the last time layout was done.

---

##### Using `overflow: hidden` to limit the repaint area

@sgunes - do you want to add some specifics about the strategy here?
