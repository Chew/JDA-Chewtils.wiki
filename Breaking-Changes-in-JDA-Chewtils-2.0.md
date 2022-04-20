Because JDA-Chewtils 2.0 relies on JDA 5, some changes need to be made internally!

Some breaking changes occurred! Watch out!

- `CooldownScope` is now its own class. It must be imported if it was used.
- `SlashCommandEvent` is replaced with an equivalent in package `com.jagrosh.jdautilities.command`. 
  
  I was able to do a simple find and replace across my project:
  
  Find: `import net.dv8tion.jda.api.events.interaction.SlashCommandEvent;`
  <br>Replace: `import com.jagrosh.jdautilities.command.SlashCommandEvent;`

- `this.getClient()` in `SlashCommand` is deprecated. Please use `event.getClient()` instead.
- `OptionHelper` is now deprecated. Please use `event.optX()` where `event` is a `SlashCommandEvent`
  - Simple fix for this is replacing `OptionHelper` with `event` and removing the `event, ` argument.
