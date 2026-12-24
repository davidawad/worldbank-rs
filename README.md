# worldbank-rs

Read any World Bank indicator, for any country, and its poverty and inequality figures from Rust with no API key.

![An indicator decoded from an invented response](docs/showcase/showcase.png)

*Real output on invented sample data; more in [docs/showcase.md](docs/showcase.md).*

`worldbank-rs` is a reusable blocking Rust client for World Bank country metadata, indicator observations, and PIP survey statistics.

## Install

```toml
[dependencies]
worldbank = { git = "https://github.com/davidawad/worldbank-rs", tag = "v0.1.0" }
```

## Usage

This example is also available as [`examples/basic.rs`](examples/basic.rs):

```rust
use worldbank::Client;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Client::new(None)?;
    let response = client.indicator("USA", "SP.POP.TOTL", None)?;
    if let Some(observation) = Client::latest_observation(&response) {
        println!("{}: {}", observation["date"], observation["value"]);
    }
    Ok(())
}
```

## Authentication

The World Bank Indicators API v2 and Poverty and Inequality Platform (PIP) API endpoints used here are public and require no key. `Client::new` accepts an optional cache directory; set `with_offline(true)` to require cached responses. No global environment variables or credentials are read by this client.

## Endpoints and data

- `GET /v2/country/{country}?format=json` decodes the country's World Bank region id and label.
- `GET /v2/country/{country-or-region}/indicator/{indicator}?format=json&mrnev=1[&source={database}]` returns the API's indicator response layout; `latest_observation` selects the newest non-null row.
- `GET /pip/v1/pip?country={ISO3}&year={year|MRV}&povline={dollars-per-person-per-day}` returns PIP country survey statistics including headcount and Gini.
- Response bodies are cached by URL digest when the caller supplies a directory. Requests retry transport errors, HTTP 429, and 5xx with bounded exponential delay and jitter.

## Terms

Terms reviewed 2026-12-15 at [World Bank Terms of Use for Datasets](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets), [World Bank public licenses](https://datacatalog.worldbank.org/public-licenses), and [World Bank Group Terms and Conditions](https://www.worldbank.org/ext/en/legal/terms-conditions).

| Question | Terms summary |
| --- | --- |
| Automated access allowed? | The World Bank describes APIs as tools for retrieving and using materials, subject to the applicable dataset terms. Requests must stay within reasonable volume; excessive or abusive usage is prohibited. This client retries sparingly and users must respect those limits. |
| Redistribution of data | World Bank-produced Data Catalog datasets default to CC BY 4.0, which permits redistribution with attribution and change notices; some datasets have other licenses. API terms restrict non-dataset materials to noncommercial uses and require binding agreements when facilitating user access. This crate distributes no upstream data; check the selected dataset and API terms before other uses. |
| Attribution required? | Yes. The terms condition permitted material use on attribution to the World Bank Group, relevant member institutions, authors, and third-party providers. Retain dataset-specific attribution too. |
| Rate limits | No numeric rate is stated in the terms reviewed. Reasonable request volume is required; excessive or abusive use may be restricted. |

Review the exact dataset and API terms before you use the data.

## Related crates

[`wbi-rs`](https://crates.io/crates/wbi-rs) is a library and command-line tool that also stores, summarizes and charts indicators. This crate only fetches and decodes, and adds the Poverty and Inequality Platform. Checked on crates.io 2026-12-24.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Unofficial client, not affiliated with or endorsed by the World Bank.
