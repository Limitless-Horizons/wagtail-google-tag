# Reference

## Settings

Each site has its own settings, under **Settings → Google tag**.

![The Google tag settings in the Wagtail admin: the measurement ID, the consent settings and the start of Leave out of tracking](images/admin-settings.jpg)

| Setting | Default | What it does |
|---|---|---|
| Measurement ID | Blank | The site's GA4 measurement ID (`G-…`). Blank means no tag. |
| Deny analytics by default in Europe | On | When on, visitors in Europe start with analytics and advertising signals denied, as in [Consent](explanation.md#consent). When off, they start like everyone else. |
| Site uses Google Ads | Off | When on, advertising signals are granted by default outside Europe, and a banner's `marketing` choice sets them. When off, they're denied for every visitor. |
| Leave out of tracking | Nothing checked | Roles that will _not_ get a tag, as a list of checkboxes. See [Who is tracked](explanation.md#who-is-tracked). |
| Track email and phone links | On | When on, a click on an email or phone link sends `contact_link_click` with `link_type` set to `email` or `phone`. |

### Leave out of tracking

Everyone gets the tag unless you check a role under **Leave out of tracking**:

| Checkbox | Who it leaves out |
|---|---|
| Anyone signed in | Every signed-in user. It overrides the rest of the list. |
| Administrators | Users with Wagtail's Administrator status |
| Signed in, with no group | Signed-in users who belong to no group |
| Each group, by name | Members of that group, such as Editors or Moderators |

A user with several roles is left out if any one of them is checked. Visitors who aren't signed in are always tracked. Groups are the ones under **Settings → Groups**, and a group you add there appears in the list.

What this setting does, and how it differs from consent, is in [Who is tracked](explanation.md#who-is-tracked).

### Permission

Wagtail registers one permission for this screen: change (`wagtail_google_tag.change_googletagsettings`). Give it to a group under **Settings → Groups**. A user without it doesn't see **Settings → Google tag**. Administrators always have it.

## Template tag

```django
{% load wagtail_google_tag %}
{% google_tag %}
```

`{% google_tag %}` renders Google's tag for the current site, with its Consent Mode defaults, and the package's script. Put it near the top of `<head>`, once per page.

It needs the request in the template context (`django.template.context_processors.request`).

### When it loads nothing

The tag's own script is always there, so [`window.wagtailGoogleTag`](#script-api) works on every page. Google's tag isn't loaded, and nothing is sent, when:

- the site's measurement ID is blank;
- the page is a Wagtail preview;
- the visitor has a role checked under [Leave out of tracking](#leave-out-of-tracking);
- the template context has no request.

### Arguments

| Argument | Default | What it does |
|---|---|---|
| `page_location` | The browser's address | The address Google Analytics records for this page, for the page view and every event on it. A path (`/downloads/link/`) is completed with the request's scheme and host; a full URL is used as it is. Empty or missing means the browser's address. See [Keep secrets out of page addresses](how-to.md#keep-secrets-out-of-page-addresses). |

The tag takes no other arguments. Parameters go on events, not on the tag: see [Page views](explanation.md#page-views).

## Script API

The tag defines `window.wagtailGoogleTag` on every page. Its functions send nothing when Google's tag isn't loaded (no measurement ID, a preview, or a visitor the site leaves out of tracking), so scripts never need to check.

### `track(name, params)`

Sends an event.

```js
window.wagtailGoogleTag.track("generate_lead", { method: "newsletter" });
```

- `name`: the event's name. Nothing is sent without one.
- `params`: an object of event parameters. Optional.

### `consent(choice)`

Updates Consent Mode with a visitor's choice.

```js
window.wagtailGoogleTag.consent({ analytics: true, marketing: false });
```

- `analytics`: `true` grants analytics storage, `false` denies it. On `false`, the package also deletes Google Analytics' cookies (`_ga` and those starting with `_ga_`) and clears the User-ID.
- `marketing`: sets the advertising signals (`ad_storage`, `ad_user_data`, `ad_personalization`), and only when **Site uses Google Ads** is on.

A key that's left out isn't changed.

### `user(id)`

Sets Google Analytics' User-ID for the events that follow. `user(null)` clears it.

```js
window.wagtailGoogleTag.user("3f6c1a52-9d0e-4c7b-8a41-5e2b7d90c1aa");
window.wagtailGoogleTag.user(null);
```

See [Set a User-ID](how-to.md#set-a-user-id) for Google's rules.

### The `wagtail-cookie-consent:change` event

An event of this name on `document`, with the same object as its `detail`, does what `consent(choice)` does:

```js
document.dispatchEvent(
  new CustomEvent("wagtail-cookie-consent:change", {
    detail: { analytics: true, marketing: false },
  }),
);
```

[wagtail-cookie-consent](https://github.com/Limitless-Horizons/wagtail-cookie-consent) sends it; any banner can.

## HTML attributes and events

### Attributes

| Attribute | On | What it does |
|---|---|---|
| `data-google-tag-event` | Any element, usually a link or button | A click on the element, or on anything inside it, sends the event named here. |
| `data-google-tag-params` | The same element | The event's parameters, as JSON. Optional. JSON that can't be read is ignored, and the event is sent without parameters. |

A click sends one event. An email or phone link with its own `data-google-tag-event` sends only that event, not `contact_link_click` as well.

### Events the package sends by itself

| Event | When | Parameters |
|---|---|---|
| `contact_link_click` | A click on a `mailto:` or `tel:` link, when **Track email and phone links** is on | `link_type`: `email` or `phone`. Never the address or number. |

Google's tag sends `page_view`, and Google Analytics' enhanced measurement sends its own events (scrolls, outbound clicks, site search), as set up in Google Analytics.
