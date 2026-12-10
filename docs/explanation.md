# Explanation

## Consent

### What the tag starts with

Before a visitor has made a choice, Google's tag starts with these Consent Mode defaults:

| Visitors | Analytics | Advertising signals |
|---|---|---|
| In the European Economic Area, the UK and Switzerland | Denied | Denied |
| Everywhere else | Granted | Denied, unless "Site uses Google Ads" is on |

Google works out where a visitor is. Denied analytics means no analytics cookies: Google Analytics receives only cookieless pings, which Google says can't directly identify an individual, and uses them to model the data that's missing. To start with analytics granted everywhere, turn off **Deny analytics by default in Europe**.

This is what Google calls advanced consent mode: the tag loads for every visitor and adjusts to their consent, rather than staying off until they agree. It keeps the most measurement Consent Mode allows. A cookieless ping still reaches Google, so check that this fits the rules that apply to your site.

### When a visitor chooses

A consent banner updates these defaults with the visitor's choice: see [Connect a consent banner](how-to.md#connect-a-consent-banner).

When a visitor refuses or withdraws analytics, the package also deletes Google Analytics' cookies (`_ga` and those starting with `_ga_`), which Google's tag would otherwise leave in place, and clears the [User-ID](how-to.md#set-a-user-id) if your site set one.

### Google Analytics' own consent settings

Google Analytics has two settings of its own that touch these defaults. They're in the property's Google tag settings, under **Admin → Data streams →** your stream **→ Configure tag settings**:

- **Override consent mode defaults:** leave it unset. If it's set, it replaces the defaults above.
- **Manage default consent settings:** choose "No. Do not automatically mark this data as consented."

### Consent and "Leave out of tracking"

These do different jobs, and neither overrides the other: see [Who is tracked](#who-is-tracked).

## Who is tracked

Two settings decide this, and they do different jobs:

- **Leave out of tracking** decides whether a visitor gets Google's tag at all. A visitor with a checked role gets no tag, and nothing about their visit is sent. Use this to leave logged-in Editors untracked, for example.
- **Consent** decides what the tag may do for everyone else. A visitor who hasn't agreed to analytics, or has withdrawn, still gets the tag, but it sets no analytics cookies and sends Google only cookieless pings. See [Consent](#consent).

Neither overrides the other. The roles you can leave out are listed in the [settings reference](reference.md#leave-out-of-tracking).

## Page views

Google's tag sends the page view itself, with the page's address and title.

Google has deprecated the `config` command, and the tags of newer Google Analytics properties ignore it. So the package sends data only on events.

The one thing you can set for a whole page is the address Google Analytics records for it: see [Keep secrets out of page addresses](how-to.md#keep-secrets-out-of-page-addresses).

## Privacy

The package sends no personal data. Email and phone link events carry only `link_type`, never the address or number. Google's own rules forbid personal data in Google Analytics, so keep it out of your own event parameters too.

- A page's address is sent with its page view. If an address holds something Google shouldn't get, see [Keep secrets out of page addresses](how-to.md#keep-secrets-out-of-page-addresses).
- A User-ID has rules of its own: see [Set a User-ID](how-to.md#set-a-user-id).
- What the tag does before and after a visitor's choice is in [Consent](#consent).
