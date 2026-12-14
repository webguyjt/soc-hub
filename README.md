# SOC Hub

The Shift Out Consulting (SOC) plugin hub for WordPress. Lists every SOC plugin on one admin screen and provides the shared accessible question library (question pool, quizzes, content pages, categories).

Each product (a11yQuiz, a11yTrivia) bundles a copy in its `soc-core/` folder. When several are active, only the newest copy loads.

To add a plugin to the Hub list, add it to `SOC_Hub_Admin::CATALOG` and have the plugin call `SOC_Hub::register_product()`.
