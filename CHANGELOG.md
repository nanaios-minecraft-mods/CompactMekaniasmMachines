# Changelog

<!--
「## <バージョン>」の節が、そのバージョンの更新履歴として CurseForge・GitHub Releases に
公開されます（.github/workflows/publish.yml）。見出しは gradle.properties の mod_version と同じ文字列に
してください。リリースするときは「## Unreleased」をそのバージョンに書き換えます。
0.2.0 は CurseForge に公開済みなので、次は 0.2.1 以上にしてください。
-->

## Unreleased

- Fixed the Thermal Evaporation machine's item slots not working (they were missing from the GUI, could not move fluids with buckets and were not saved).
- Fixed a server crash in the Fission Reactor when `burnRate` is set higher than `tankCapacity` in the config.
- The waste tank of the Fission Reactor now has its own config value, `wasteTankCapacity`. If you changed `tankCapacity`, the waste tank is back to the default (18,000,000 mB).
- Fixed fluids in tanks being lost when the machine is broken.
- Mekanism and Mekanism: Generators are now declared as required dependencies, so a missing one is reported by name instead of crashing.
