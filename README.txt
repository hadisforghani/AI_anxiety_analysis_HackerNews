Stories were retrieved from Hacker News using the Algolia search_by_date API.
Although the temporal window and query parameters are fixed, repeated executions of the same API calls may return slightly different sets of stories.

We thought this behavior is due to the non-deterministic nature of the search endpoint, which relies on a live and continuously updated index. In particular, story ranking and pagination may vary across requests.

To ensure full reproducibility of the analysis, the list of selected stories and the corresponding comments were saved to external CSV files after the initial data collection step. All subsequent analyses are performed exclusively on these frozen datasets, without re-querying the API.