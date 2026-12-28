# Model 7

**Who shoots when the star sits?**

My college basketball research started with a simple question. If you change one player, how much of the game changes with them?

**[Swap a player](https://luke-jones.ljjones31.chatgpt.site/model-7/)** · [View the demo code](demo/index.html)

Bench the leading scorer. Compare the other players’ shot attempts over the same 100 shots.

Reed usually takes 35 of every 100 shots. Gray comes off the bench for him. The model splits those 100 attempts in proportion to the five active players’ shot weights and gives any leftover attempts to the largest fractional remainders. Ellis goes from 23 shots to 31.

## What’s here

I work with historical lineups, substitutions and play-by-play data. This small model uses invented players and fixed shot weights. It makes no game forecasts.

To run the example offline, download [demo/index.html](demo/index.html) and open it in a browser. Reset starts over.

Main project tools · Python · ClickHouse · Apache Iceberg

[Luke Jones](https://github.com/lukejones3) · [All demos](https://luke-jones.ljjones31.chatgpt.site/)
