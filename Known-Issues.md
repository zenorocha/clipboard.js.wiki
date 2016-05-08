Bootstrap's modal enforce focus for accessibility reasons but that causes problems with [LOTS of third-party libraries](https://github.com/twbs/bootstrap/issues?q=is%3Aissue+enforceFocus+is%3Aclosed), including clipboard.js.

You can turn off this functionality by doing...

*Bootstrap 3*
```js
$.fn.modal.Constructor.prototype.enforceFocus = function() {};
```

*Bootstrap 4*
```js
$.fn.modal.Constructor.prototype._enforceFocus = function() {};
```

If you want to know exactly what you're overriding, check the [`_enforceFocus`](https://github.com/twbs/bootstrap/blob/10606a73bcbfc6c723d60e2a1069c921afff0d2a/js/modal.js#L139-L149) function implementation.

> Originally reported at [#155](https://github.com/zenorocha/clipboard.js/issues/155)

---

jQuery UI's Dialog also enforce focus for accessibility purposes. You can disabled that by running:

```js
$.ui.dialog.prototype._focusTabbable = $.noop;
```

If you want to understand what you're overriding, check the [`_focusTabbable`](https://github.com/jquery/jquery-ui/blob/63448148a217da7e64c04b21a04982f0d64aabaa/ui/widgets/dialog.js#L300-L326) function implementation.

> Originally reported at [#187](https://github.com/zenorocha/clipboard.js/issues/187)

---

On IE9-11 there's a prompt that asks if the user wants to allow access to his/her clipboard.

<img width="373" alt="screen shot 2015-10-14 at 8 49 20 pm" src="https://cloud.githubusercontent.com/assets/398893/10504423/33c8fa90-72b5-11e5-8ca9-1a1b0a342e9f.png">

If the user allows, everything will work as expected. But if the user denies access, it will still emit the `success` event. The root cause of the problem is that `document.execCommand` returns true even if it does not have permissions.

> Originally reported at [#77](https://github.com/zenorocha/clipboard.js/issues/77)