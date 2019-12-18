# Feature discussion

## Support web share target

Experimental branch: https://github.com/noyainrain/micro/tree/share-target

## Web app directories

* [Appscope](https://appsco.pe/)
* [PWA Directory](https://pwa-directory.appspot.com/)

Considered alternatives:

* [Outweb](https://outweb.io/)  
  No submission status, no maintenance (see https://github.com/mariusclaret/outweb/issues/2)
* [pwa.rocks](https://pwa.rocks/)  
  No maintenance (see https://github.com/pwarocks/pwa.rocks/issues/288)

Note that it would also be possible to publish on platform app stores, at least with considerable effort:

* [PWA Builder](https://www.pwabuilder.com/)
* [TWA](https://developers.google.com/web/updates/2019/02/using-twa)

## Keyboard shortcut compatibility

* Not all characters are available across keyboard layouts, e.g. ``¥`` with German layout
* "Alt Graph" characters are produced with different modifiers depending on platform and thus
  * combinations with "Alt Graph" characters are not availabe accross platform, e.g. ``ß`` on Windows (would be ``Alt+Control+ß``)
  * combinations with ``Alt`` are not available across platform, e.g. ``Alt+S`` on macOS (would be ``Alt+ß``)

To ensure combatibility, do not define shortcuts with ``Alt`` and only use characters available across keyboard layouts, without "Alt Graph" (e.g. ``A-Z``, ``0-9``, ``.,``, ...).

Non-Latin keyboard layouts are typically used in combination with a secondary latin layout and users can switch layouts to activate shortcuts. For an improved experience, native software may match shortcuts against all installed layouts (e.g. ``Ψ`` and ``C`` with Greek layout), but unfortunately there is no adequate web API.

## Cancellation of blocking operations

Using signals to interrupt blocking operations is not always possible in Python:

> Python signal handlers are always executed in the main Python thread, even if the signal was received in another thread.

Mechanism inspired by [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal):

```python
class CancelSignal:
    cancelled: bool
    on_cancel: Optional[Callable[[], None]]

    def cancel(self):
        self.cancelled = True
        if self.on_cancel:
            self.on_cancel()
```

Example for `bzpoptimed()`:

```python
def bzpoptimed(..., signal: CancelSignal = None):
    if signal:
        signal.on_cancel = partial(r.publish, channel, 'int')
    ...
    while True:
        ...
        if signal and signal.cancelled:
            raise CancelledError()
        p.get_message(...)
```

## Issue types

**bug.critical**: Bug that disables a substantial feature, use case or the entire app. For non-deterministic /
performance bugs, functionality is considered disabled if fail rate > success rate / run time >>
expected time.

## Error reports

Data (here for client / JavaScript, but should be similar for server / Python):

* Time
* Error message
* Stack
* State:
  * URL
  * User
  * Device
  * No way to create memory / core dump for JavaScript (e.g. see
    https://github.com/getsentry/sentry-javascript/issues/990), alternatives:
    * window (globals)
    * document.documentElement.innerHTML (DOM)
    * ...
    * ([How to create a Python memory dump?](https://unix.stackexchange.com/questions/11185/dump-process-core-without-killing-the-process))
  * localStorage
  * ...
* "Breadcrumbs", i.e. user interaction, navigation, ... (e.g. see
  https://docs.sentry.io/learn/breadcrumbs/?platform=javascript)

Store as file in home (too large for log / email and should also work in case of database error) and
log error message along with report file name.

UI consent (if needed, depending on data):

* We'd kindly like to ask your permission to send error reports to help us fix 'em all.
* An error report contains information about the action(s) that lead to the error (e.g. which
  button(s) you clicked)
* Yes, Not now, Never

## Data concepts

* Value object (struct): `{__type__}`, `JSONifiable`
  * Temporary
  * Immutable
  * Equality
* Entity: `{__type__, id}`, `Object(JSONifiable)`
  * Persistent
  * Mutable
  * Identity
* Collection: `{count, items, slice}`, `Collection`  
  Collection of entities; more precisely, a view to a slice of a collection

## API stability

* Always return objects for REST API:
  * Incompatible change: `"meow"` -> `["meow", 2]`
  * Compatible change: `{"a": "meow"}` -> `{"a": "meow", "b": 2}`
* Use options for functions:
  * Incompatible change: `foo(a, x=None)` -> `foo(a, b, x=None)`
  * Compatible change: `foo(a, *, x=None)` -> `foo(a, b, *, x=None)`
  * JavaScript: `foo(a, {x: null} = {})`

### Function update path

* Input change: Overload
* Behaviour / output change: Overload with feature toggle

```python
class OnType:
    pass
On = OnType()

@overload
def foo(a: int, *, bar: OnType) -> str:
    pass
@overload
def foo(a: int, *, bar: None = None) -> int:
    pass
def foo(a: int, *, bar: OnType = None) -> Union[str, int]:
    if bar is None:
        return a + 1
    return str(a + 1)

foo(2)
foo(2, bar=On)
foo(2, bar=On if args.get('bar', False) else None)
```

```js
foo(a, {bar: false} = {}) {};
```

### Object update path

If type of attribute or behaviour of method changes (which we cannot handle otherwise, e.g. conforms
to a protocol and cannot be called with an additional feature flag):

1. Deprecate old name and add new functionality with alternative name
2. Switch old name over to new functionality
3. Optional: Remove alternative name (extra cost, requires another change by API user)

```python
class Cat:
    fur: int
    coat: str

class Cat:
    fur: str
    coat: str
```

```json
{"__type__": "Cat", "fur": 2, "coat": "tabby"}

{"__type__": "Cat", "fur": "tabby", "coat": "tabby"}
```

### Dependencies

Major dependency updates are breaking changes.

If micro and a micro user share the same dependency `A 1.*` and micro upgrades to `A 2.*`, we break the user's deployment, because different incompatible versions cannot be installed next to each other. According to the [SemVer FAQ](https://semver.org/#what-should-i-do-if-i-update-my-own-dependencies-without-changing-the-public-api), dependency updates should not be considered breaking unless the public API changes. We would however argue that the *package* is part of the public API.

It may be possible to make a major dependency update non-breaking by supporting both versions for a deprecation period, but this would likely result in a non-justifiable amount of workaround code.

## Collection extensions

```python
class WithAuthors:
    def __init__(self):
        self.authors = Collection(RedisSortedSet('{}.authors'.format(self.ids.key), self.app.r.r),
                                  app=self.app)

    def on_add(self, item):
        """Subclass API."""
        self.app.r.zadd(self.authors.ids.key, time.time(), item.author.id)

    def on_remove(self, item):
        """Subclass API."""
        if item.author.id not in set(item.author.id for item in self):
            self.app.zrem(self.authors.ids.key, item.author.id)

    def json(self, *, slc):
        return {'authors': self.authors.json(slc=slc)}

class Comments(Collection, WithAuthors):
    def __init__(self):
        super().__init__()
        WithAuthors.__init__(self)

    def comment(self):
        # ...
        self.on_add(comment)

    def json(self):
        return {
            **super().json(),
            **WithAuthors.json(self, slc=slice(0:2))
        }

# Maybe trashed count is not so relevant, but nice example of additional collection meta data
class WithTrashable:
    def __init__(self):
        self.__key = '{}.meta'.format(self.ids.key)

    @property
    def trashed_count(self):
        return int(self.app.hget(self.__key, 'trashed_count'))

    def on_trash(self, item):
        self.app.r.hincrby(self.__key, 'trashed_count', 1)

    def on_restore(self, item):
        self.app.r.hincrby(self.__key, 'trashed_count', -1)

    def json(self):
        return {'trashed_count', self.trashed_count}
```

## Experimental type annotations

We step-by-step introduce type annotations for micro on a provisional bases to
see how it works out in a dynamic language like Python.

Some stumbling blocks:

* [Pylint does not understand @overload](https://github.com/PyCQA/pylint/issues/1581)
* Generic class with default argument:
  * Problem: User can annotate class with e.g. `Foo[A]` while default implementation uses `B`
  * [Default value for TypeVar is not implemented](https://github.com/python/mypy/issues/4236)
  * Could be solved (effortfully) with overloading `__new__` and two different subclasses

Annotate micro as typed: http://mypy.readthedocs.io/en/latest/installed_packages.html

## SVG icons

Cloned content of `<use>` is [placed and layed out](https://www.w3.org/TR/SVG2/struct.html#UseLayout)
in the current container with the given width, height and preserveAspectRatio of the referenced
symbol. If width and height are set to 100%, the cloned content scales to the container (centered to
keep the aspect ratio). The container size is not influenced by the cloned content and must be
explicitly set, either for each icon (e.g. with `.fa-w-X`) or for all icons to the same size.

```html
<svg class="svg-inline--fa"><use href="{{ icons_url }}#angle-down"></use></svg>
```

## Type hints

Type hints may further improve code quality, but we should first investigate how they interact with the dynamic nature of Python. Experimental branch: https://github.com/noyainrain/micro/tree/type-hints

## Auto-Disabled button

If the button is triggered, it will suspend (disable), then after the promise resume (enable). If
the button disabled property is modified inbetween (e.g. by the promise itself), we lose this
change.

```js
// Suspend:
this.suspended = true;
this.disabledResume = false;
// Resume:
this.suspended = false;
this.disabled = this.disabledResume;

class Button {
    set disabled(value) {
        if (this.suspended) {
            this.disabledResume = value;
        } else {
            super.disabled = value;
        }
    }
}
```

## Generalized data binding transforms

At the moment transforms are special functions that receive ctx as first argument. We could rather
make ctx available as special variable, which can be passed to transforms that really need it.

```js
let stack = [null].concat(data, micro.bind.transforms);
// ...
stack[0] = {ctx};
// data-content="list ctx posts 'post'"
```

## Event templates

```js
Object.assign(this.eventTemplates, {
    "purr": ".foo-purr-event-template"
});
this.eventData = {makeURL: foo.makeURL};
```

```js
let elem = document.importNode(ui.querySelector(ui.eventTemplates[event.type]).content, true);
micro.bind.bind(elem, Object.assign({event}, this.eventData));
li.appendChild(elem);
```

## Roadmap outline

1. MVP / Beta 1:
   * Target: App is usable in a minimal form. User mistakes are correctable.
   * Audience: Groups the developers are themselves part of
   * Feedback channel: Direct
2. Beta 2:
   * Target: App is usable on a daily basis. Core functionality is implemented. Purpose is clearly apparent to first time users. Feedback from Beta 1 is incorporated.
   * Audience: Social networks of the developers
   * Feedback channel: Social networks / App
3. Beta 3:
   * Target: App monitoring is available. Feedback from Beta 2 is incorporated.
   * Audience: Public, announced on various platforms, e.g.:
     * [Product Hunt](https://www.producthunt.com/)
     * [Hacker News](https://news.ycombinator.com/)
     * [Awesome-Selfhosted](https://github.com/Kickball/awesome-selfhosted)
   * Feedback channel: App / Platforms
4. Stable:
   * Target: Features expected from a self-contained app are implemented. Feedback from Beta 3 is incorporated.

## Watchable.unwatch()

```js
unwatch(prop, onUpdate) {
    let i = (watchers[prop] || []).findIndex(f => f === onUpdate);
    if (i === -1) {
        throw new Error();
    }
    watchers.splice(i, 1);
}
```

## Data binding

Sophisticated user listing:

```html
<p data-title="joinText list.authors ', ' map 'name'">
    <span class="fa fa-pencil"></span>
    <span data-content="join list.authors 'user' ', ' 3">
        <template><micro-user></micro-user></template>
        <template data-name="overflow">
            + <span data-content="sub list.authors.length 3"></span>
        </template>
    </span>
</p>
```

Format:

```html
<span data-content="format 'Hello {user}!' 'user' user.name">
<span data-content="format 'Hello {user}!'">
    <template name="user"><micro-user data-user="user"></micro-user></template>
</span>
```

Translate (calls format):

```html
<span data-content="translate 'hello' 'user' user.name">
```

Advanced translation example:

```html
<p>
    <span data-content="translateEditedBy list.authors">
        <template data-name="authors">
            <span data-content="join list.authors 'user' ', ' 3">
                <template><micro-user></micro-user></template>
            </span>
        </template>
    </span>
</p>
<script>
    this.data.translateEditedBy = (ctx, authors) => {
        let n = authors.length;
        return micro.bind.translate(ctx, n > 3 ? "edited-by-overflow" : "edited-by", "n", n);
    }
    {
        "edited-by": "edited by {authors}",
        "edited-by-overflow": ["edited by {authors} and {n} other", "edited by {authors} and {n} others"]
    }
</script>
```

## Update strategies

* Python / JavaScript API:
  * Breaking changes okay
  * User decides update time
  * Sometimes non-breaking changes are not possible or only with disproportionate effort:
    * (JavaScript) Convert `<custom-element>` from/to `<div is="custom-element">` (can only be registered once)
* Web API:
  * Breaking changes only after deprecation period
  * Service provider decides update time, user needs time to make adjustments

## New features and API stability

Assume that micro introduces a new announcement feature with the following API:

* type `Announcement`
* Attribute `Application.announcements`
* DB key `announcements`
* endpoint `/api/announcements`
* page `/announcements`
* ...

If an existing micro application already makes use of any of those names, this could lead to breaking behavior (e.g. micro code modifies `Application.announcements` or posts to `/api/announcements` and they have different, unexpected semantics).

How can we solve this? New features that involve the extendable API could be major releases. New features could be introduced behind a feature toggle with a minor release and enabled by default with a major release. DB keys could be prefixed with `micro`.