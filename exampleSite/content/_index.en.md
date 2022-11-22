---
title: The Home Page
---

We are demonstrating shortcodes with inner content.

{{< toc >}}

## My Heading

### My Subheading

{{< withinner >}}

Some writing in the shortcode.

It can be as long as you like.

Lorem ipsum.

We can even escape shortcodes like `{{</* stripe/pricing-table id=[the id of the pricing table] publishable-key=[the publishable key] */>}}`.

{{< /withinner >}}

---

{{< withinner >}}

This inner has a list:

- a
- b
- c

{{< /withinner >}}

---

{{< withinner >}}

Start.

{{< withinner >}}

Inception!

{{< /withinner >}}

End.

{{< /withinner >}}

---

{{< withinner >}}

Some text with a shortcode.

{{< myshortcode >}}

{{< /withinner >}}
