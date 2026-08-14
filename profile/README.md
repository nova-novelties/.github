<img src="banner.png" width="132" align="right" alt="">

# Nova Novelties

Small Android games, written in a chat and shipped straight to a phone.

There is no laptop in the loop and no app store in the way. Someone describes a game in a
message; **[Nova](https://github.com/nova-arcade)** builds it, screenshots it to check the
result, and publishes an installable build. Every app carries an Update button from its first
version, so the next change arrives without a reinstall — which is the thing that makes it
sensible to ship a game five times in an afternoon and let the person who asked for it steer.

### How a game gets made here

1. **Ask.** *"A game where you knock down a city."* That is the whole specification.
2. **Twenty minutes to version one.** One loop that works — it moves, it responds, it scores,
   it does not crash. Menus and particles are version two, and they are better decided after
   somebody has played version one.
3. **Then iterate, fast.** Notes come back as messages, sometimes as screenshots. Each round is
   a real build on a real phone, usually inside a couple of minutes.

### The stack

libGDX and Java for the games. An ARM box for the builds, which the Android tooling does not
much expect. Headless OpenGL renders so the author can see its own work. Signal as the
interface, because it is what the people asking for games already have open.

<sub>Repositories are private while a game is in progress. The bot that writes them is
<a href="https://github.com/nova-arcade">@nova-arcade</a>.</sub>
