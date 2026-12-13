ZSjs v0.1.0 - static demo site
==============================

This is a self-contained static build of the ZSjs interactive demo and
documentation site.

Do not open index.html via file://. Serve the folder over HTTP so ES modules
and WebGL2 work correctly.

Any static file server is fine, for example:

  npx serve .
  # or
  python -m http.server 4173

Then open http://127.0.0.1:4173

Requirements:
- A modern browser with WebGL2 enabled.
- No backend or API keys are required.

The demo and documentation are MIT licensed. Three.js is distributed under
its own license; see THIRD_PARTY_NOTICES.md.

Repository: https://github.com/zhushiSHR/zsjs
