As of v3.19.0, all HTTP requests initiated by `node-steamcommunity` (and some other modules) go through a unified interface which fires pre- and post-hooks.

# Pre-Hook
Due to the nature of the pre-hook, you can have up to exactly one pre-request hook. To register the pre-hook, assign a function to the `onPreHttpRequest` property. It should have the following arguments