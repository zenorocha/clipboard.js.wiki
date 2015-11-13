Due to security restrictions imposed by browser vendors, user interaction is required in order copy/cut to work. A simulated click event using JavaScript does not work as this would enable clipboard poisoning.

> Originally reported at [#127](https://github.com/zenorocha/clipboard.js/issues/127)

---

On IE11 you can't copy a `<table>` element. A simple workaround is wrapping it with a `<div>` then all works well.

> Originally reported at [#93](https://github.com/zenorocha/clipboard.js/issues/93)

---

In Safari on iOS, only `<input>` and `<textarea>` elements are selected.

> Originally reported at [#124](https://github.com/zenorocha/clipboard.js/issues/124)

---

As a browser restriction, it is required that the selector in the first argument refer to a valid element in the page.

> Originally reported at [#127](https://github.com/zenorocha/clipboard.js/issues/127)

---