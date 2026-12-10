# How-to

## Set up Google Analytics

These are set in Google Analytics, not in Wagtail. All of them are under **Admin** in your property.

1. **Data retention.** Under **Data collection and modification → Data retention**, choose how long Google Analytics keeps event data: 2 months, which is the default, or 14 months. Match what your privacy notice says.
2. **Enhanced measurement.** Under **Data collection and modification → Data streams →** your stream, check that **Enhanced measurement** is on. It's what sends scrolls, outbound clicks and site search. The search page in Wagtail's project template works as it is: its `?query=` is one of the parameters Google looks for.
3. **Key events.** Under **Data display → Events**, mark the events that count as results for you, such as `generate_lead`. An event appears there once Google Analytics has received it. To set one up before that, create the event there under its exact name, with **Create with code** and no default value.
4. **Custom dimensions.** A parameter on one of your events shows in reports only after you create a custom dimension for it. Under **Data display → Custom definitions**, create one with the scope **Event** for each parameter you want to report on. For the package's own event, that's `link_type` on `contact_link_click`. Type the parameter's name if the list doesn't offer it. A dimension fills in only from the day you create it.
5. **Google tag settings.** Under **Data collection and modification → Data streams →** your stream **→ Configure tag settings**:
   - **Allow user-provided data capabilities:** when it's on, Google's tag may look for email addresses on your pages. Turn it off if no email address should reach Google Analytics.
   - **Override consent mode defaults:** leave it unset, as in [Consent](explanation.md#consent).
   - **Manage default consent settings:** choose "No. Do not automatically mark this data as consented."

   Some of these are behind **Show more**. If Google asks you to publish a new version, do: the settings don't apply until then.
6. **Reporting identity,** if your site sets a [User-ID](#set-a-user-id). Under **Data display → Reporting identity**, choose **Blended** or **Observed**: both use the User-ID. To follow one person, use the **User explorer** technique under **Explore**; it's also where you delete one person's data if they ask.
7. **Check that it works,** as in [Test your setup and troubleshoot](#test-your-setup-and-troubleshoot).

## Send events

### From a link or button

Add `data-google-tag-event` to any link or button to send that event when it's clicked. Add parameters as JSON in `data-google-tag-params`:

```html
<a href="/pricing/"
   data-google-tag-event="select_content"
   data-google-tag-params='{"content_type": "cta", "content_id": "pricing-hero"}'>
  See pricing
</a>
```

A click sends one event. An email or phone link with its own `data-google-tag-event` sends only that event, not `contact_link_click` as well.

### From a script

The tag defines `window.wagtailGoogleTag`. It's there on every page, and sends nothing when the tag isn't loaded, so scripts never need to check:

```js
window.wagtailGoogleTag.track("generate_lead", { method: "newsletter" });
```

### See them in reports

A parameter on one of your events shows in Google Analytics' reports only after you create a custom dimension for it: see item 4 of [Set up Google Analytics](#set-up-google-analytics).

The attributes and the function are listed in the reference: [HTML attributes and events](reference.md#html-attributes-and-events) and [Script API](reference.md#script-api).

## Connect a consent banner

Google's tag starts with the defaults described in [Consent](explanation.md#consent). A consent banner updates these defaults with the visitor's choice, in either of two ways:

```js
// Call the function
window.wagtailGoogleTag.consent({ analytics: true, marketing: false });

// Or send this event on document
document.dispatchEvent(
  new CustomEvent("wagtail-cookie-consent:change", {
    detail: { analytics: true, marketing: false },
  }),
);
```

`analytics` sets analytics storage. `marketing` sets the advertising signals, and only when **Site uses Google Ads** is on. A banner that runs on each page load once a visitor has chosen should send the choice each time, as early as it can: Google's tag waits half a second for that update before it sends anything, and a choice that arrives later misses the page view.

The event comes from [wagtail-cookie-consent](https://github.com/Limitless-Horizons/wagtail-cookie-consent), a companion package, but any banner can send it or call the function. With that package, put `{% google_tag %}` before `{% cookie_consent %}`.

In Google Analytics, check the two consent settings in item 5 of [Set up Google Analytics](#set-up-google-analytics).

## Set a User-ID

If your site knows who a visitor is, it can give Google Analytics its own ID for them, so that their visits are counted as one person's across sessions and devices. This is Google Analytics' [User-ID](https://support.google.com/analytics/answer/9213390) feature:

```js
window.wagtailGoogleTag.user("3f6c1a52-9d0e-4c7b-8a41-5e2b7d90c1aa");

// When the visitor is no longer known, or has asked you to stop
window.wagtailGoogleTag.user(null);
```

Call it on each page where you know the visitor, as early as you can. The ID goes on the events that follow, not on the page view Google's tag has already queued; Google Analytics connects a session's earlier events to the ID once it arrives.

The package doesn't decide who a visitor is or whether they've agreed: that's your site's job. Google's rules for the feature are yours to meet:

- **No personal information in the ID.** Use a random ID of your own, never an email address or a name, hashed or not. It can be 256 characters at most.
- **The visitor's consent to connecting their activity.** Google requires it before you join what a visitor did before and after you knew who they were. Agreeing to analytics cookies in a banner isn't that consent. Ask for it separately, in plain words.
- **Notice.** Say in your privacy notice that you use an identifier this way.

When a visitor refuses or withdraws analytics, the package clears the User-ID along with [Google Analytics' cookies](explanation.md#when-a-visitor-chooses). If they allow analytics again, call `user()` again.

In Google Analytics, choose a reporting identity that uses the User-ID: item 6 of [Set up Google Analytics](#set-up-google-analytics).

## Keep secrets out of page addresses

Google Analytics records the address of every page it sees. Some addresses hold something Google shouldn't get: a signed download link, an unsubscribe or password-reset link, an order number. Whoever has such a link can use it, and Google's own rules say [the URL path must be free of personal information](https://support.google.com/analytics/answer/6366371).

You don't have to take analytics off those pages. Give the tag the address to report instead:

```django
{% google_tag page_location="/downloads/link/" %}
```

Google Analytics then records `https://example.com/downloads/link/` for the page view and for every event on that page, in place of the browser's address. Leave the argument out, or empty, and nothing changes.

### One tag in a base template

Most sites have `{% google_tag %}` once, in a base template. Pass it a variable that only the views with a secret in their address set:

```django
{# base.html #}
{% google_tag page_location=analytics_location %}
```

```python
# views.py
def download(request, token):
    ...
    return TemplateResponse(
        request,
        "downloads/link.html",
        {"analytics_location": "/downloads/link/", ...},
    )
```

On every other page the variable is unset, so the tag reports the browser's address as before.

### What to pass

- **A path** (`/downloads/link/`) is completed with the request's scheme and host. Google requires a full URL.
- **A full URL** is used as it is.
- The address doesn't have to exist on your site. It's a name for the page in your reports, so use the same one for every visitor.
- Google reads up to 1,000 characters.

### The referrer needs its own fix

The page a visitor opens next tells Google Analytics where they came from, and browsers send the full previous address to pages on the same site. Limit that on the response of the page with the secret:

```python
response.headers["Referrer-Policy"] = "strict-origin"
```

The next page then learns only your site's address. Django's `SecurityMiddleware` leaves a `Referrer-Policy` header that's already set.

Use `strict-origin`, not `no-referrer`, on a page with a form: Django's CSRF protection checks where a form was sent from, and with `no-referrer` it refuses the form.

### What this doesn't cover

- **Query parameters.** Google Analytics can redact named query parameters and email addresses itself: Admin → Data streams → your stream → Redact data. That setting doesn't reach a secret in the path, which is what `page_location` is for.
- **Your server's own logs,** which record the real address of every request.

### How it works

The tag queues `gtag('set', 'page_location', …)` before Google's script starts, which is how Google documents overriding it. We checked it against Google's tag: the page view and later events carry the address you gave, and the browser's address isn't sent.

## Add the tag to templates outside your base template

A template that doesn't extend your base template, such as a 404 page, needs the tag too:

```django
{% load wagtail_google_tag %}
...
{% google_tag %}
```

## Allow the tag in a Content Security Policy

If your site has a Content Security Policy, allow Google's tag in it. Google lists the sources Google Analytics needs in its [Content Security Policy guide](https://developers.google.com/tag-platform/security/guides/csp#google_analytics): `https://www.googletagmanager.com` for scripts, and more for images and connections. The package itself uses no inline scripts.

## Test your setup and troubleshoot

### Test

Visit your site, click around, and watch Google Analytics' **Realtime** report (**Reports → Realtime**). Google gives Realtime's delay as typically a few minutes, with no guarantee. Select an event there to see the parameters sent with it. If your own role is checked under **Leave out of tracking**, visit while signed out of Wagtail.

### Troubleshoot

- **No tag on the page:** the measurement ID is blank, your role is left out, the page is a preview, or `collectstatic` hasn't run. Run `python manage.py check` too: it warns when the request isn't in the template context.
- **Nothing in Realtime:** wait a few minutes, and turn off any ad blocker or tracking protection in your browser.
- **A parameter isn't in reports:** create a custom dimension for it (item 4 of [Set up Google Analytics](#set-up-google-analytics)).
- **A Google tag setting has no effect:** publish the new version (item 5 of [Set up Google Analytics](#set-up-google-analytics)).
- **Little data from Europe:** expected while analytics is denied by default. See [Consent](explanation.md#consent).
