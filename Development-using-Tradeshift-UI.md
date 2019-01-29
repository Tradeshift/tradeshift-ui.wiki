Here are some guidelines when using Tradeshift UI in your web app.

* Never override the CSS of any class that begins with `.ts-`.

If you do this, there are no guarantees that when we release a new version of Tradeshift UI, we won't break the code you wrote. We might change some of the class names, we might change the ordering and use `:after` and `:before` elements differently that the previous release and these would be changes that would only break how your app looks but none of the tests would catch it.

* Never name any of your CSS classes starting with `.ts-`.

We reserve that namespace for Tradeshift UI and all the components, we often work on new features that aren't exposed on the documentation site ( http://ui.tradeshift.com/ ), but the CSS for them is loaded on every page. It might have similar consequences like above.


* Always use `@ts-*` variables for colors (`@ts-color-${colorname}`), units (`@ts-unit-*`), z-indexes (`$ts-zindex-*`) (maybe with some extra math (like this: `z-index: @ts-zindex-topbar + 1;`)), font families (`@ts-fontstack-*`), font sizes (`@ts-fontsize-*`) and animation durations (`@ts-transition-*`).

Variables from Tradeshift UI: https://github.com/Tradeshift/tradeshift-ui/blob/master/src/runtime/less/ts-variables.less

* As an added bonus, we also have a bunch of mixins that might help you with writing more efficient LESS code.

Mixins from Tradeshift UI: https://github.com/Tradeshift/tradeshift-ui/blob/master/src/runtime/less/ts-mixins.less