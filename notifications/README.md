# Shopify notification email templates

Customized Shopify order notification email templates for **Ready Steady Shade**.

## House style (applied to all templates)

- **Header**: solid brand purple `#5e17eb` background, white & bold order number, logo and order number vertically aligned.
- **Font**: Roboto Condensed throughout (with Arial fallback).
- **Footer contact**: `support@readysteadyshade.com`.
- **Action buttons**: stacked vertically — full-width "View your order" with a centered "or Visit our store" beneath it.

## Templates

| File | Shopify notification |
| --- | --- |
| `shipping_confirmation.liquid` | Shipping confirmation — includes the clickable "Track Your Order" carrier card |
| `out_for_delivery.liquid` | Out for delivery (no tracking number) — WhatsApp note + delivery address |
| `out_for_delivery_with_tracking.liquid` | Out for delivery (with tracking number) — "Track Your Order" carrier card |
| `ready_for_pickup.liquid` | Ready for pickup — pickup location + order summary |
| `picked_up_by_customer.liquid` | Picked up by customer |
| `order_canceled.liquid` | Order canceled |
| `refund_notification.liquid` | Refund notification |
| `payment_receipt.liquid` | Payment receipt |
| `order_edited.liquid` | Order edited ("Your order was updated") |
| `return_created.liquid` | Return created — return shipping label / instructions + return summary |
| `return_request_declined.liquid` | Return request declined — reason note + return summary |

## "Track Your Order" card

On the templates that have a tracking number, the entire card is a single clickable
button linking to the carrier's tracking page, showing **Carrier** and **Tracking Number**
as matching label/value pairs in white Roboto Condensed.

## Usage

Paste the contents of a file into the corresponding template under
**Shopify Admin → Settings → Notifications → [notification] → Edit code**
(select all, delete, paste), then **Save**.
