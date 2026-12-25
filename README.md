# Paid Click Quality

A web tag template that flags suspicious paid clicks as they land, so ad conversions and remarketing can skip them and GA4 can report on them. It looks at visits that arrive with an ad click ID (`gclid`, `gbraid`, `wbraid`, `msclkid`, `fbclid`, `ttclid` or `li_fat_id`) and pushes a verdict, a score and the reasons to the dataLayer.

## Why

Google Ads and Microsoft Advertising already filter the invalid clicks they detect, but some get through: automated browsers, the same click replayed, or one browser clicking your ads again and again. When those clicks fire conversions or join remarketing lists, they teach the ad platforms to find more of the same. This template catches some of them before your conversion tags fire.

It flags clicks. It can't prove click fraud, see IP addresses or stop a click being charged.

## Set up

1. Add the template from the gallery, or import `template.tpl` under **Templates**.
2. Tag Manager doesn't let templates read the browser's `navigator` object, so add three **JavaScript Variable** variables: `navigator.webdriver`, `navigator.userAgent` and `navigator.language`.
3. Create three tags from the template:
   - **Check the visit**, firing on **All Pages**. Pick the three variables in **Browser details**.
   - **Record a sign of a person**, firing on your scroll depth, click and form start triggers.
   - **Wait over**, firing on a **Timer** trigger that fires once, for example after 8000 ms.
4. Add a trigger exception to your Google Ads, Microsoft Ads and Meta conversion and remarketing tags: Data Layer Variable `paid_click_quality` equals `suspicious`.
5. To report on it, send the `paid_click_quality` event to GA4 and register its parameters (below).

## What it checks

| Reason | Points | When |
|---|---|---|
| `automated` | 3 | `navigator.webdriver` is true: the browser is controlled by automation |
| `headless` | 3 | the user agent names a headless browser (HeadlessChrome, PhantomJS) |
| `click_id_reused` | 3 | the same click ID arrived before, more than 30 minutes ago (a reload doesn't count) |
| `repeat_clicks` | 2 | three or more different paid clicks from this browser within 24 hours (both settable) |
| `no_interaction` | 1 | no scroll, click or form start before the timer fired |
| `language_mismatch` | 1 | the browser's language isn't one you list (optional) |

A score of 3 or more (settable) is `suspicious`; anything lower is `ok`.

## What it pushes

```js
{
  event: 'paid_click_quality',
  paid_click_quality: 'suspicious',             // or 'ok'
  paid_click_score: 7,
  paid_click_reasons: 'automated,headless,no_interaction', // or 'none'
  paid_click_source: 'google_ads',              // google_ads, microsoft_ads, meta, tiktok, linkedin
  paid_click_stage: 'after_wait'                // landing, after_wait or session
}
```

A verdict is pushed on landing, again after the timer if there was no sign of a person, and on every later page for 30 minutes (`session`), so a conversion on another page can still check it.

## GA4 custom definitions

| Name | Scope | Type | Description |
|---|---|---|---|
| `paid_click_quality` | Event | Dimension | Verdict on a paid click: ok or suspicious. Sent with the paid_click_quality event. |
| `paid_click_reasons` | Event | Dimension | Why a paid click was flagged, comma-separated (automated, headless, click_id_reused, repeat_clicks, no_interaction, language_mismatch), or none. Sent with the paid_click_quality event. |
| `paid_click_source` | Event | Dimension | Ad platform of the click ID: google_ads, microsoft_ads, meta, tiktok or linkedin. Sent with the paid_click_quality event. |
| `paid_click_stage` | Event | Dimension | When the verdict was pushed: landing, after_wait or session. Sent with the paid_click_quality event. |
| `paid_click_score` | Event | Metric (points) | Points behind the verdict, 0 to 13; 3 or more is suspicious by default. Sent with the paid_click_quality event. |

## Things to know

- **Consent:** the reuse and repeat checks keep a short click history in localStorage (`mo_paid_clicks`: the last 20 click IDs and times, and the latest verdict). By default it's only read and written with `ad_storage` consent. Without it, those two checks are skipped and the others still run.
- **When consent is withdrawn:** the template stops reading and writing the history, but doesn't delete it. Have your consent banner run `localStorage.removeItem('mo_paid_clicks')` when advertising is refused, and list `mo_paid_clicks` in your cookie policy.
- **Not a complete answer:** bots that click an ad but never load the page can't be seen in the browser. Compare ad clicks with GA4 sessions that carry a click ID to find those.
- **Your own tests:** automated test runs will be flagged, as they should be.

## Permissions

Reads the seven click ID query parameters, reads and writes `mo_paid_clicks` in localStorage, uses template storage, reads `ad_storage` consent and pushes to the `dataLayer`. Nothing is sent anywhere by the template itself.

## Licence

Apache License 2.0. See [LICENSE](LICENSE).

Built and maintained by Marc Alexander at [Metric Owl](https://www.metricowl.co.uk), a GA4 and Google Tag Manager consultancy in London. Issues and suggestions are welcome.

> **Email notice:** the Metric Owl email address is for legitimate enquiries only, such as questions about this template. Unsolicited marketing emails will be reported.
