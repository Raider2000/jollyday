# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Jollyday is a Java library that calculates public/bank holidays for a given
year, country, and optional state/region. Holiday data is stored as XML
files (one per country/calendar) under `src/main/resources/holidays/` and is
read from the classpath at runtime. Descriptions are localized via Java
resource bundles.

- Group/Artifact: `de.jollyday:jollyday`
- Current branch targets the **0.5.x** line: Java Time API (`java.time`) +
  `threeten-extra`, JAXB-generated config classes.
- License: Apache License 2.0 (every source file carries the Apache 2.0
  header — copy it from a neighboring file when creating new files).
- File encoding: UTF-8 everywhere (properties files included).

## Build & Test

This is a standard Maven project (no wrapper script; use the system `mvn`).

```bash
mvn clean compile          # generates JAXB classes (de.jollyday.config) from src/main/xsd/Holiday.xsd, then compiles
mvn test                    # run the full test suite (JUnit 5)
mvn -Dtest=HolidayDETest test         # run a single test class
mvn -Dtest=HolidayDETest#testManagerDEInterval test   # run a single test method
mvn package                 # build the jar (also runs javadoc, sources, OSGi bundling via bnd, jakarta transform)
```

Notes:
- `de.jollyday.config.*` classes (e.g. `Configuration`, `Holidays`, `Fixed`,
  `ChristianHoliday`, ...) are **generated** at build time from
  `src/main/xsd/Holiday.xsd` via the `jax-maven-plugin` (xjc), into
  `target/generated-sources/jaxb`. They do not exist in source control —
  run `mvn generate-sources` (or `compile`) before relying on IDE
  navigation/completion for these types.
- Supports JDK 8, 11+ (see the `jdk1`, `jdk11`, `jdk9` Maven profiles in
  `pom.xml`, which adjust compiler source/target and add `--add-opens` for
  reflective access used by tests). The sandbox here has JDK 21.
- CI is Travis (`.travis.yml`): runs `mvn clean ... package ... coveralls:report`
  across openjdk8/oraclejdk11/openjdk11, plus a SonarCloud analysis.
- Use the provided `code-formatter.xml` (Eclipse formatter profile) for Java
  formatting.

## Architecture

### Core flow
1. `HolidayManager.getInstance(...)` (in `de.jollyday`) is the main entry
   point. It is abstract; the concrete implementation class is looked up
   from `jollyday.properties` (`manager.impl`, with per-country overrides
   like `manager.impl.jp`).
2. `ManagerParameters` / `ManagerParameter` build the parameters (country
   code, state hierarchy args, overriding `Properties`, or a custom `URL`).
   `ConfigurationProviderManager` merges configuration from
   `DefaultConfigurationProvider` (classpath `jollyday.properties`) and
   `URLConfigurationProvider` (user-supplied URL/properties overrides).
3. `DefaultHolidayManager.doInit()` calls
   `ConfigurationDataSource.getConfiguration(...)` —
   `XmlFileDataSource` loads `holidays/Holidays_<cc>.xml` from the classpath
   and unmarshals it via JAXB (`XMLUtil`) into a `de.jollyday.config.Configuration`
   tree (`Configuration` → `Holidays` + nested `SubConfigurations`, mirroring
   the country/state hierarchy).
4. `JapaneseHolidayManager` (`de.jollyday.impl`) extends the default manager
   with Japan-specific rules (e.g. substitute holidays).
5. `getHolidays(year, args...)` walks the `Configuration` tree (descending
   into `SubConfigurations` matching the hierarchy `args`, e.g.
   `{"ny"}` for US/New York) and runs each registered `HolidayParser` over
   the `Holidays` element for that node.
6. Each holiday rule type in the XML (`Fixed`, `ChristianHoliday`,
   `IslamicHoliday`, `HinduHoliday`, `HebrewHoliday`,
   `EthiopianOrthodoxHoliday`, `RelativeToFixed`, `RelativeToWeekdayInMonth`,
   `FixedWeekdayInMonth`, `FixedWeekdayBetweenFixed`,
   `FixedWeekdayRelativeToFixed`, `RelativeToEasterSunday`) has a matching
   parser in `de.jollyday.parser.impl`, wired in `jollyday.properties` via
   `parser.impl.de.jollyday.config.<Type>=...`. Parsers implement
   `HolidayParser` (via `AbstractHolidayParser`) and turn config entries into
   `Holiday` (date + `descriptionPropertiesKey` + `HolidayType`).
7. Results are cached per (year + hierarchy args) in `HolidayManager`'s
   internal `Cache`; manager instances themselves are cached per
   `ManagerParameter` (`HolidayManager.setManagerCachingEnabled(false)` to
   disable).

### Package layout (`src/main/java/de/jollyday`)
- `de.jollyday` — public API: `HolidayManager`, `Holiday`, `HolidayType`,
  `HolidayCalendar` (enum of all supported calendar codes),
  `CalendarHierarchy`, `ManagerParameter(s)`.
- `de.jollyday.impl` — `DefaultHolidayManager`, `JapaneseHolidayManager`.
- `de.jollyday.parameter` — `ManagerParameter` implementations
  (`CalendarPartManagerParameter`, `UrlManagerParameter`, `BaseManagerParameter`).
- `de.jollyday.configuration` — `ConfigurationProvider`/`ConfigurationProviderManager`
  and `impl/` (default + URL-based property providers).
- `de.jollyday.datasource` — `ConfigurationDataSource` abstraction and
  `impl/XmlFileDataSource`.
- `de.jollyday.parser` / `de.jollyday.parser.impl` — one parser per XML
  holiday-rule type.
- `de.jollyday.util` — `CalendarUtil` (date helpers), `XMLUtil` (JAXB
  marshalling), `ResourceUtil` (resource bundle lookups for descriptions),
  `ClassLoadingUtil`, `Cache`.
- `de.jollyday.caching` — `HolidayManagerValueHandler` (manager instance cache key/factory).
- `module-info.java` — JPMS module `de.jollyday`, exports only `de.jollyday`
  (everything else, including generated `de.jollyday.config`, is internal).

### Resources (`src/main/resources`)
- `jollyday.properties` — wiring: manager impl, datasource impl, parser
  implementations per config type.
- `holidays/Holidays_<code>.xml` — one file per supported calendar
  (`HolidayCalendar` enum lists the codes, lower-cased for filenames, e.g.
  `Holidays_de.xml`, `Holidays_us.xml`, plus special calendars like
  `Holidays_nyse.xml`, `Holidays_target.xml`, `Holidays_lme.xml`,
  `Holidays_dj_stoxx.xml`, `Holidays_nsye_euronext.xml`).
- `descriptions/country_descriptions*.properties` — localized names for
  countries/states/regions, keyed `country.description.<hierarchy.path>`
  (e.g. `country.description.de.by` = "Bavaria"). Locales: default
  (English), `de`, `en`, `fr`, `nl`, `pt`.
- `descriptions/holiday_descriptions*.properties` — localized names for
  holidays, keyed `holiday.description.<KEY>` where `<KEY>` matches a
  holiday's `descriptionPropertiesKey` in the XML (e.g. `NEW_YEAR`,
  `ASSUMPTION_DAY`). Locales: default, `de`, `en`, `fr`, `nl`, `pt`, `sv`.

### Schema (`src/main/xsd/Holiday.xsd`)
Defines the holiday XML format and is the source of truth for the
JAXB-generated `de.jollyday.config` classes. A `Configuration` has a
`hierarchy` id + `description`, a `Holidays` block, and recursive
`SubConfigurations` (one per child region, with its own `hierarchy` id).
Every holiday element extends the abstract `Holiday` type, which carries
common attributes: `validFrom` / `validTo` (year bounds), `every`
(`HolidayCycleType`: `EVERY_YEAR`, `2_YEARS`, `ODD_YEARS`, ...),
`descriptionPropertiesKey`, and `localizedType` (`OFFICIAL_HOLIDAY` /
`UNOFFICIAL_HOLIDAY`, default official). `MoveableHoliday` types
(`Fixed`, `ChristianHoliday`) additionally support `MovingCondition`
(`substitute`/`with`/`weekday`) for "if it falls on X, observe on Y" rules.

## Working with holiday calendar data (most common change)

To add/adjust a holiday for an existing country/region, edit the relevant
`src/main/resources/holidays/Holidays_<cc>.xml`. Find the right
`<tns:Configuration>` / `<tns:SubConfigurations>` node by `hierarchy`
(matches state/region codes, e.g. `de` → `by` → `mu` for Germany → Bavaria →
Munich) and add a holiday element of the appropriate type, e.g.:

```xml
<tns:Fixed month="MAY" day="1" descriptionPropertiesKey="LABOUR_DAY"/>
<tns:Fixed month="OCTOBER" day="31" validFrom="2017" validTo="2017" descriptionPropertiesKey="REFORMATION_DAY"/>
<tns:ChristianHoliday type="EASTER_MONDAY"/>
```

- If `descriptionPropertiesKey` is new, add the
  `holiday.description.<KEY> = ...` entry to **every**
  `descriptions/holiday_descriptions*.properties` file (default + de/en/fr/nl/pt/sv) —
  `ISOCodesTest` verifies the default English bundle has matching keys across
  locales (en vs de cross-check), and missing keys render as "undefined".
- New countries need a `HolidayCalendar` enum entry, a
  `country.description.<cc> = ...` entry in every
  `descriptions/country_descriptions*.properties`, and a new
  `Holidays_<cc>.xml`.
- Run `mvn -Dtest=XMLValidationTest test` after editing XML — it validates
  every file in `holidays/` against `Holiday.xsd`.
- Run `mvn -Dtest=ISOCodesTest test` after editing description properties —
  it checks ISO code counts and that all locales define the same keys.

## Testing conventions

- Tests use JUnit 5 (`org.junit.jupiter`), Mockito, Hamcrest, and XMLUnit.
- Per-country tests live in `src/test/java/de/jollyday/tests/Holiday<CC>Test.java`
  and extend `AbstractCountryTestBase` (`src/test/java/de/jollyday/tests/base`).
- The base class's `validateCalendarData(countryCode, year[, assertAllHolidaysChecked])`
  pattern compares the real `Holidays_<cc>.xml` calendar (`HolidayManager.getInstance(countryCode)`)
  against an "expected" test calendar loaded from
  `src/test/resources/holidays/Holidays_test_<cc>_<year>.xml`
  (`HolidayManager.getInstance("test_<cc>_<year>")`), checking both the
  region hierarchy and the holiday dates per region for that year.
  - When adding/changing holidays for a country, add or update the
    corresponding `Holidays_test_<cc>_<year>.xml` test fixture so the
    comparison stays meaningful (use `assertAllHolidaysChecked=true` to also
    fail on unexpected extra holidays).
- Parser unit tests live in `src/test/java/de/jollyday/tests/parsers/`, one
  per parser implementation, constructing `de.jollyday.config.*` objects
  directly and asserting on parsed `Holiday` results.
- `XMLValidationTest` validates the XSD itself and every production holiday
  XML file against it.
- `ISOCodesTest` cross-checks country description resource bundles across
  locales.
- All new/modified source files should keep the Apache 2.0 license header
  used throughout the codebase.
