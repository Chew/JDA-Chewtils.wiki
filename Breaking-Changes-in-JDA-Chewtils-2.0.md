Because JDA-Chewtils 2.0 relies on JDA 5, some changes need to be made internally!

As of now, no changed need to be made to your specific JDA-Chewtils setup. Keep in mind to update your code to reflect JDA 5 stuff, however!

<details>
<summary>
Breaking changes as of the Interactions Rework
</summary>

If you are not using [#45](https://github.com/Chew/JDA-Chewtils/pull/45), this is of no concern to you (yet).

Some breaking changes occurred! Watch out!

- `CooldownScope` is now its own class. It must be imported if it was used.
- `SlashCommandEvent` is replaced with an equivalent in package`com.jagrosh.jdautilities.command`. 

I was able to do a simple find and replace across my project:

Find: `import net.dv8tion.jda.api.events.interaction.SlashCommandEvent;`
<br>Replace: `import com.jagrosh.jdautilities.command.SlashCommandEvent;`

- `this.getClient()` in `SlashCommand` is deprecated. Please use `event.getClient()` instead.
- `OptionHelper` is now deprecated. Please use `event.optX()` where `event` is a `SlashCommandEvent`
  - Simple fix for this is replacing `OptionHelper` with `event` and removing the `event, ` argument.

</details>