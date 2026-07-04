# @feedfusion/reviews-react

Official React Server Component for [FeedFusion](https://www.feed-fusion.com) Google Reviews.

Renders your Google Business Profile reviews server-side in Next.js App Router apps, with
Schema.org JSON-LD emitted into the initial HTML — visible to search engines *and* AI crawlers
that don't execute JavaScript.

> **Status: pre-release scaffold.** The component ships with FeedFusion Google Reviews v1.
> Docs will live at [feed-fusion.com/docs/integrations/google-reviews](https://www.feed-fusion.com/docs/integrations/google-reviews).

## Planned usage

```tsx
import { GoogleReviews } from "@feedfusion/reviews-react";

export default function Page() {
  return <GoogleReviews embedId="..." publicKey="..." />;
}
```

## License

MIT © Joana Parente
