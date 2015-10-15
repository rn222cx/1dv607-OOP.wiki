# Run Instructions For Workshop 3
## Open Source Code
Open the repro directly in [Visual Studio](git-client://clone?repo=https%3A%2F%2Fgithub.com%2Frn222cx%2F1dv607-OOP), clone down the repro localy or download it as a [zip-file](https://github.com/rn222cx/1dv607-OOP/archive/master.zip). The path to the correct solution is `\1dv607-OOP\Workshop 3 - Design Using Patterns\BlackJack`.
## Run Realese Build
[Download the .exe-file](https://github.com/rn222cx/1dv607-OOP/raw/master/Workshop%203%20-%20Design%20Using%20Patterns/BlackJack/BlackJack.exe) and run it as normal.
## Test Soft 17 Hit Strategy
Change variable `testSoft17Strategy` to `true` in `InternationalNewGameStrategy.NewGame()` and make sure that `internationalNewGameStrategy` in `RulesFactory.GetNewGameRule()` is set to `true`.