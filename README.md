# hive-olympus-deepseek

<!-- hive-badges -->

[![Clojars Project](https://img.shields.io/clojars/v/io.github.hive-agi/hive-olympus-deepseek.svg)](https://clojars.org/io.github.hive-agi/hive-olympus-deepseek)
[![cljdoc](https://cljdoc.org/badge/io.github.hive-agi/hive-olympus-deepseek)](https://cljdoc.org/d/io.github.hive-agi/hive-olympus-deepseek/CURRENT)
[![release](https://github.com/hive-agi/hive-olympus-deepseek/actions/workflows/release.yml/badge.svg)](https://github.com/hive-agi/hive-olympus-deepseek/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

<!-- /hive-badges -->

Olympus in the DeepSeek Harness (dsh). This brick has no code: it is one
manifest that mounts `hive-olympus.harness/addon-ctor` with
`{:olympus/host "hive.deepseek"}`. The core (`hive.olympus`) renders the agent
grid as one `:ui/show-panel` per tab; the brick hands those ops to
`hive.deepseek`'s `:vessel/dispatch!`, and dsh shows them in its Hive sidebar.

```
resources/META-INF/hive-addons/hive-olympus-deepseek.edn
```

Requires `hive.olympus` and `hive.deepseek` mounted in the same hive.

## Test

hive-olympus is not yet published, so point at a sibling checkout:

```
clojure -Sdeps "$(cat local.deps.edn)" -M:test
```

with an untracked `local.deps.edn`:

```clojure
{:deps {io.github.hive-agi/hive-olympus {:local/root "../hive-olympus"}}}
```

MIT licensed.
