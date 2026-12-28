# GERT

GERT (Government Exchange Rate Tool) is a Windows console application that downloads official exchange rates and saves them in a text file. It is written in C#.

## Currencies

Each code selects one source:

- `eur`: European Central Bank
- `gbp`: Bank of England
- `chf`: Swiss customs administration
- `czk`: Czech National Bank
- `pln`: National Bank of Poland
- `huf`: National Bank of Hungary
- `rom`: National Bank of Romania
- `rub`: Bank of Russia
- `hrk`: Zagrebačka banka, Croatia

## Usage

Without arguments, the program asks for the currency and the date:

```powershell
GERT_v1.1.exe
```

With arguments, the date uses the format `dd/MM/yyyy`:

```powershell
GERT_v1.1.exe eur 15/02/2019
```

- Without a date, the program takes the current day.
- Without a rate on that date, it goes back one day at a time until it finds one.
- For `pln` and `rub`, it always takes the latest rates.

The result appears on the screen and in the folder `output`, in a file such as `currency_EUR_20190215.txt`.

## State of the sources

The program dates from 2019. On 28 December 2026, a request to each address gave this result:

- **Response received:** `eur`, `gbp`, `czk`, `rub` and `hrk`
- **No usable response:** `chf`, `pln`, `huf` and `rom`

Croatia has used the euro since 2023, so the `hrk` rates have lost their purpose. A source that changed its page or its address needs an update in the C# file of the country.

## Build

Open `GERT_v1.1.csproj` in Visual Studio, with .NET Framework 4.6.1. NuGet installs the only dependency, HtmlAgilityPack.
