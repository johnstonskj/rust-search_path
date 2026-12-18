# Crate search_path

Provides a very simple search path file finder.

[![Apache-2.0 License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![MIT License](https://img.shields.io/badge/license-mit-118811.svg)](https://opensource.org/license/mit)
![maintenance-status](https://img.shields.io/badge/maintenance-passively--maintained-yellowgreen.svg)
[![crates.io](https://img.shields.io/crates/v/search_path.svg)](https://crates.io/crates/search_path)
[![GitHub stars](https://img.shields.io/github/stars/johnstonskj/rust-search_path.svg)](https://github.com/johnstonskj/rust-search_path/stargazers)

[![Rust Workflow](https://github.com/johnstonskj/rust-search_path/actions/workflows/rust.yml/badge.svg)](<https://github.com/johnstonskj/rust-search_path/actions/workflows/rust.yml>)
[![Security Audit Workflow](https://github.com/johnstonskj/rust-search_path/actions/workflows/security-audit.yml/badge.svg)](<https://github.com/johnstonskj/rust-search_path/actions/workflows/security-audit.yml>)
[![Coverage Status](https://codecov.io/github/johnstonskj/rust-search_path/graph/badge.svg?token=1HGN6M4KIT)](<https://codecov.io/github/johnstonskj/rust-search_path>)
[![docs.rs](https://docs.rs/search_path/badge.svg)](https://docs.rs/search_path)

-----

The `SearchPath` type allows for the finding of files using a series of search
directories. This is akin to the mechanism a shell uses to find executables
using the `PATH` environment variable. It can be constructed with a search path
from an environment variable, from a string, or from a list of either string or
`Path`/`PathBuf` values. Typically the _find_ methods return the first matching
file or directory, but the `find_all` method specifically collects and returns a
list of all matching paths.

## Constructors

The `SearchPath` type also has `From<>` implementations for `PathBuf`,
`Vec<PathBuf>`, `Vec<&Path>`, `Vec<&str>`, `String`, and `&str`. In the case of
vector values, or a single `PathBuf`, each path value will be used as-is without
trying to split it into components. In the case of individual `String` and
`&str` values the value will be split using the platform specific path separator
into individual paths components.

## Example

The following example shows the common pattern of finding an executable command
on the command line.

```rust
use search_path::SearchPath;
use std::path::PathBuf;

fn which_command(cmd_name: &str) -> Option<PathBuf> {
    let search_path = SearchPath::new("PATH").unwrap();
    search_path.find_file(&PathBuf::from(cmd_name))
}
```

-----

## License(s)

The contents of this repository are made available under the following
licenses:

### Apache-2.0

> ```text
> Copyright 2025 Simon Johnston <johnstonskj@gmail.com>
> 
> Licensed under the Apache License, Version 2.0 (the "License");
> you may not use this file except in compliance with the License.
> You may obtain a copy of the License at
> 
>     http://www.apache.org/licenses/LICENSE-2.0
> 
> Unless required by applicable law or agreed to in writing, software
> distributed under the License is distributed on an "AS IS" BASIS,
> WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
> See the License for the specific language governing permissions and
> limitations under the License.
> ```

See the enclosed file [LICENSE-Apache](./LICENSE-Apache).

### MIT

> ```text
> Copyright 2025 Simon Johnston <johnstonskj@gmail.com>
> 
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the “Software”), to deal
> in the Software without restriction, including without limitation the rights to
> use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of
> the Software, and to permit persons to whom the Software is furnished to do so,
> subject to the following conditions:
> 
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
> 
> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
> PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
> HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
> OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
> SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
> ```

See the enclosed file [LICENSE-MIT](./LICENSE-MIT).

### Contributions

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.

-----

## Changes

### Version 0.1.5

* Feature: modernize `Cargo.toml`:
  * `edition` now 2024,
  * `authors` and `readme` removed,
  * `includes` added to ignore development files,
  * lint configuration all held in one place.
* Build: updated both rust and audit workflows.
* Build: added cargo deny configuration.
* Build: added mise task tool/task configuration.
* Build: added cargo tarpaulin configuration and coverage goal file.
* Fix: [#1](https://github.com/johnstonskj/rust-search_path/issues/1)
  Update API to use `AsRef<Path>`.

### Version 0.1.4

* Feature: Added new constructor `path` as a simple shortcut.

### Version 0.1.3

* Feature: Added implementation of IntoIterator to extract paths.

### Version 0.1.2

* Feature: Added a dedup method.

### Version 0.1.1

* Completed documentation.
* Added Github builds.
* Fixed bug in test cases for Windows builds.

### Version 0.1.0

* Initial commit.
