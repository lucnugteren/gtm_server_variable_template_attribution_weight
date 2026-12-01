# Attribution Weight Variable Template for Server GTM

Use this server GTM variable template to send each ad platform only its own share of a conversion. Google Ads, Meta and every other platform claim 100% of every conversion they can link to a click. When someone clicked a Meta ad on Monday and a Google Ads ad on Wednesday, both platforms count the full order value, and both bidding algorithms learn from a value that is too high.

This template reads the visitor's profile from the [Identity Graph tag template](https://github.com/lucnugteren/gtm_server_tag_template_identity_graph), looks at the paid channels that person touched within your lookback, and returns the share for one platform. Put it in the conversion value of that platform's tag.

## Example

Order of €120. Within the last 30 days the visitor came in via Meta, then direct, then Google Ads.

| Model | Google Ads | Meta |
|---|---|---|
| Linear | €60 | €60 |
| Position based | €60 | €60 |
| First click | €0 | €120 |
| Last click | €120 | €0 |
| Discount (1/3 per other paid channel) | €80 | €80 |

The direct session does not count. Only the paid channels you tick share the conversion.

## Models

| Model | Share for a platform |
|---|---|
| Linear | 1 divided by the number of paid channels touched |
| Position based | 40% to the first paid channel, 40% to the last, 20% split over the ones in between. With two channels, 50/50. |
| First click | 1 for the paid channel that came first, 0 for the rest |
| Last click | 1 for the most recent paid channel, 0 for the rest |
| Discount | 1 minus the discount for every other paid channel. The shares of all platforms do not add up to 1. |

A platform that was not touched gets 0. When the visitor has no analytics consent, no profile is found, or no paid channel was touched within the lookback, the template returns what you choose under **No consent or no profile found**.

**Consent.** The Identity Graph tag only stores touchpoints for visitors who consent, so for everyone else there is no journey to weigh. Instead of giving those orders full credit, set a **default weight**: the average share this platform gets in your consented conversions (for example 0.7 for Google Ads). A touch on a visit where someone rejected cookies is never stored, so a journey with mixed consent still over-credits the channels the visitor did consent on.

## Installation

1. Set up the [Identity Graph tag template](https://github.com/lucnugteren/gtm_server_tag_template_identity_graph) first.
2. Download [`template.tpl`](template.tpl).
3. In your server GTM container, go to **Templates**, then **Variable Templates**, then **New**.
4. Open the menu in the top right, click **Import**, and select `template.tpl`.
5. Click **Save**.
6. Create one variable per platform you send conversions to, for example **Attribution Weight - Google Ads** and **Attribution Weight - Meta**.
7. Set **Return** to **Weighted value** and fill in your order value (or profit) variable under **Value**.
8. Use the variable as the conversion value in that platform's conversion tag.

A variable cannot see which tag reads it, so every platform needs its own variable.

## Settings

| Field | Default | Description |
|---|---|---|
| Storage, collections | Stape Data Store, `ln_profiles`, `ln_ids` | Must match the Identity Graph tag. |
| Platform | | The platform this variable returns the share for. |
| Model | | Linear, position based, first click, last click or discount. |
| Discount per other channel | `0.3333` | Only for the discount model. |
| Lookback | `30` days | Paid touchpoints older than this are ignored. |
| Paid channels | | Use the same selection as in the Identity Graph tag. With nothing ticked, every channel except Other paid counts. |
| Consent check | Auto | Reads `analytics_storage` from `x-ga-gcs` or `consent_settings`. Without consent the variable does no lookup at all. |
| No consent or no profile found | | Full credit (1), a default weight, or no credit (0). |
| Default weight | `0.7` | Only for the default weight option: the average share this platform gets among your consenting buyers. |
| Return | | The weight (0 to 1) or the weighted value. |
| Value | | The order value or profit to weigh. Only for weighted value. |
| Email | Event data | Used when the cookie is missing, and to combine the cookie profile with the email profile on the event where they first meet. |

## Before you switch your bidding

- Start with the weighted conversion as a secondary conversion action, next to your current one. Compare them for a few weeks.
- Your total conversion value drops. Lower your tROAS target before you make the weighted conversion primary, or the algorithm will cut volume.
- The conversion count stays 1. This works for value-based bidding (tROAS, maximise conversion value), not for tCPA.
- A weight of 0 still sends a conversion with value 0. Add a trigger condition to skip the tag in that case if you prefer.
- Keep sending the full value to GA4 and BigQuery, and add the weight as a parameter, so you can evaluate the model later.

## Limitations

- It only sees visitors who consent. Everyone else gets the default weight.
- Server GTM only sees visits. A platform's impact through ad views without a click is not counted.
- Google's data-driven attribution still splits the value you send between Google Ads clicks.
- The model is rule based. It gives the bidding algorithms a more honest value, not the absolute truth.

## Companion templates

- [Identity Graph tag template](https://github.com/lucnugteren/gtm_server_tag_template_identity_graph), required for this variable.
- [Profit Calculation variable template](https://github.com/lucnugteren/gtm_server_variable_template_profit) for accurate profit as conversion value.
- [Shopify Custom Pixel](https://github.com/lucnugteren/shopify_custom_pixel) for a GTM dataLayer in Shopify checkout.
- [Purchase Count tag template](https://github.com/lucnugteren/gtm_web_tag_template_purchase_count) for new vs. returning customers in Google Ads.
- [User ID tag template](https://github.com/lucnugteren/gtm_web_tag_template_user_id) for external ID matching in Meta.
- [Restore GCLID tag template](https://github.com/lucnugteren/gtm_web_tag_template_restore_gclid) for Safari-stripped click IDs.

More at [lucnugteren.com/resources](https://lucnugteren.com/resources).
