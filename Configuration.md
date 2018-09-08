ExCourtbot is configurable via mix config. The following refers to configuration that should be placed in `config/courtbot.exs`.

At a high level ExCourtbot is configurable in the following way:
- Import source and field mapping (CSV, and eventually JSON)
- Case lookup details
- Case validation rules
- Locales
- (Depending on deployment method)* Import and notification time

## Base configuration


```elixir
locales: %{
  "en" => "12083144089"
},
types: %{
  "criminal" => ~r//,
},
court_url: "https://mycourts.idaho.gov/",
import_time: "0 9 * * *",
notify_time: "0 13 * * *"
```
- `locales`
- `types`
- `court_url`
- `import_time`
- `notify_time`

## Importer

```elixir
importer: %{
  file: "../test/excourtbot_web/data/boise.csv",
  type:
    {:csv,
     [
       {:has_headers, true},
       {:headers,
        [
          {:date, "%-m/%e/%Y"},
          nil,
          nil,
          nil,
          {:time, "%k:%M:%S"},
          :case_number,
          nil,
          nil,
          nil
        ]},
     ]}
}

```
- `file` or `url`
- `type`
  - `has_headers`
  - `headers`: Is a keyword with `:headers` as the key and an list of mappings to your CSV data.
    - `date` and `time`: Syntax for defining formats can be found [here](https://hexdocs.pm/timex/Timex.Format.DateTime.Formatters.Strftime.html).