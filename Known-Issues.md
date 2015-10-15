On IE9 - IE11 there's a prompt that asks if the user wants to allow a page to access his/her clipboard.

<img width="373" alt="screen shot 2015-10-14 at 8 49 20 pm" src="https://cloud.githubusercontent.com/assets/398893/10504423/33c8fa90-72b5-11e5-8ca9-1a1b0a342e9f.png">

If the user allows, everything will work as expected. But if the user denies access, it will still emit the `success` event. The root cause of the problem is that `document.execCommand` returns true even if it does not have permissions.

> Originally reported at [#77](https://github.com/zenorocha/clipboard.js/issues/77)