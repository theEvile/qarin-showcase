# Search and Result Filtering

Qarin's search pipeline combines source retrieval with query-aware matching and comparison rules.

The behavior is conditional: not every query or source follows every filtering stage.

## Bilingual matching

The search engine supports matching across English and Arabic product terms, including a curated set of brand-name spelling aliases.

For example, a query containing a supported brand spelling can match a listing that uses another recognized spelling of that same brand.

English plural normalization also helps match common variations such as singular and plural product terms.

This is not general translation between Arabic and English. It is rule-based matching using recognized terms and brand aliases.

## Arabic query behavior

Arabic electronics queries are filtered by the search engine.

Other Arabic queries currently rely on each store's own search results and bypass the engine's general filtering stage.

For example, an Arabic query for a television can enter the filtering pipeline, while an Arabic query for a non-electronics product can pass through the source results without that filtering.

## Accessory filtering

The engine can exclude accessory-like listings when the user did not explicitly request an accessory.

For example, a search for a phone can exclude a phone case or screen protector from the main matching results.

If the query itself asks for an accessory, those listings are not excluded by this rule.

Sources with reliable built-in matching are passed through without this filter. Therefore, accessory filtering is not universal across all sources.

## Fallback query

When a source returns fewer than the configured minimum number of raw results for a multi-word query, the engine can retry using the query's first meaningful token.

For example, a hypothetical query such as "Samsung smart television" may trigger a broader retry using "Samsung" if the initial source response is too small.

Retried results go through the same matching rules. Sources with only brand-level matches are left out of the comparison view.

## Price comparison and outliers

For comparison, Qarin first selects the lowest-priced eligible listing from each matched source.

It then calculates a median-based price band and excludes source-level prices outside that band from the comparison set.

For example, if several sources return similar prices but one source returns an unusually high price, that result may be excluded from the comparison card.

This comparison step does not mean that the original search results are deleted.

## Cache behavior

Search results use a source-aware cache.

The default cache time-to-live is six hours. Some sources have longer configured periods, including twelve-hour and forty-eight-hour overrides.

The cache policy is applied per source, rather than assuming that every retailer has identical retrieval characteristics.

A cache entry is not a guarantee that a retailer's current price or availability has remained unchanged.
