# bidama-hizuke

hizuke (日付): Gregorian date arithmetic — is_leap, day_of_week

hizuke (日付): a blue bidama: Gregorian date arithmetic — is_leap, day_of_week

## Use

In a project's Bluefile:

```
source("bidama-hizuke", "github:pleme-io/bidama-hizuke", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("hizuke", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/hizuke/hizuke.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/hizuke` with its history.
