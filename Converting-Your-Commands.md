# Converting Your Commands
This describes how you can adapt your existing Discord bot slash commands to the preferred Rendezvous command style. This will inevitably be an idiosyncratic process, but you can follow by example to learn what to look out for.

## Follow by Example: /fetch from Condemned Souls
`/fetch` is one of the main ways users interact with Condemned Souls. Here are some of the quirks of this command:
* Simple from the user's perspective: no options to fill in
* Some things can prevent the command from completing which we need to check, but not that much
* Considerable backend code to actually execute the command
* User feedback is quite involved: If it works, there is a full breakdown of XP earned; if it fails, there are a few different error messages that can appear.
* User feedback is sent in the form of a traditional message, not an embed, and there are no buttons, caching, etc.

### Existing Code
Here is the code for the command in plain JavaScript we're starting with. Like a lot of Discord command code that doesn't use Rendezvous, it isn't very readable, but I've trimmed some things for the sake of learning. I call out what to notice with `// (comments surrounded in parentheses)`:
```js
// (This file exports a SlashCommandBuilder object and a function which runs the command from start to finish)
data: new SlashCommandBuilder()
    .setName('fetch')
	.setDescription('Fetches a soul!'),
    async execute(interaction) {
        // (VALIDATING: Can we run the command?)
	if (!await isGuildSetup(interaction)) {
		interaction.reply({ content: 'This bot has not been setup yet.\n\nTell an admin to use /guildjoin first!', ephemeral: true });
		return;
	} else if (!await isUserSetup(interaction, interaction.user.id)) {
		interaction.reply({ content: 'You have not joined the soul fetchers!\n\nTo get started, use /join.', ephemeral: true });
		return;
	} else {
                // (Note the misleading else here, validation isn't truly done)
		const currentTimestamp = dayjs();
		let guildData;
		try {
			guildData = await getGuildData(interaction.guild.id);
		} catch (err) {
			interaction.reply({ content: 'This command failed. The bot was unable to reach our servers', ephemeral: true });
			return;
		}
		let fetcherData;
		try {
			fetcherData = getSoulData(interaction, interaction.member.id);
		} catch (err) {
			interaction.reply({ content: 'This command failed. The bot was unable to reach our servers', ephemeral: true });
			return;
		}
		let condemnedData;
		try {
			condemnedData = getSoulData(interaction, guildData.condemnedMember);
		} catch (err) {
			interaction.reply({ content: 'This command failed. The bot was unable to reach our servers', ephemeral: true });
			return;
		}

		// Check if the member is the condemned soul
		if (isMemberCondemnedSoulWithGuildQuery(interaction.member, guildData)) {
			interaction.reply({ content: 'Try as you might, you cannot fetch a soul while you yourself are condemned.', ephemeral: true });
			return;
		}

		if (Math.abs(currentTimestamp.diff(guildData.schedule.past.time, 'second')) < (20 + 1)) {
			if (getMemory(interaction.client, interaction.guild.id).membersWhoFetched.includes(interaction.member.id)) {
				interaction.reply({ content: 'You\'ve already fetched this soul.', ephemeral: true });
				return;
			}
                        // (SOLVING: At last, we are actually performing the command successfully)
			const soulCaught = getSoulByIdOrDefault(guildData.schedule.past.soulTypeId);
			const soulValue = getSoulValue(soulCaught);
			const isFirstFetch = getMemory(interaction.client, interaction.guild.id).membersWhoFetched.length === 0;
			let earnedSoulXPMultiplier = isFirstFetch ? 2 : soulValue;
			let multiplierMessages = `${isFirstFetch ? '🕐 **First fetch!** *x2 XP*\n' : ''}`;
			if (Math.abs(currentTimestamp.diff(guildData.schedule.past.time, 'second')) > (18 + 1)) {
				earnedSoulXPMultiplier *= 2;
				multiplierMessages += '🕚 **Buzzer-beater!** *x2 XP*\n';
			}
			if ((await condemnedData).souls > 0 && (await condemnedData).souls - soulValue <= 0) {
				earnedSoulXPMultiplier *= 4;
				multiplierMessages += '☠️ **Condemned soul defeated!** *x4 XP*\n';
			}
                        // (Doing some backend data manipulation, not stuff the user sees directly in the response)
			try {
                                userFetchedSoul(interaction, interaction.user.id, soulValue, earnedSoulXPMultiplier); // (shortening this)
			} catch (err) {
				console.error(`Error in fetch: could not save to database: ${err}`);
				interaction.reply({ content: 'An error occurred while processing this command (could not update database values).', ephemeral: true });
				return;
			}
			// (DESCRIBING: Putting the successful reply to the user together)
			const emojiId = getDiscordEmojiNameAndId(soulCaught.emoji)[1];
			const soulEmoji = interaction.client.emojis.cache.get(emojiId);
			let replyContent = `You have fetched a ${soulEmoji} ${soulCaught.name} ${soulEmoji} soul worth **${soulValue} ${soulValue === 1 ? 'soul!' : 'souls!'}**\n\n`;
			replyContent += `${multiplierMessages}🏦 = **__+${soulValue * earnedSoulXPMultiplier} XP__**\n\n`;
			const levelUps = getLevelUps((await fetcherData).soulXP, (await fetcherData).soulXP + soulValue * earnedSoulXPMultiplier);
			replyContent += `${levelUps ? levelUps : ''}`;
			replyContent += `${getXPBar((await fetcherData).soulXP + soulValue * earnedSoulXPMultiplier)}`;
			if ((await condemnedData).souls - soulValue <= 0) {
				replyContent += `\n\n👑 **The Condemned Soul can be dethroned!** Use \`/souls \`<@${guildData.condemnedMember}> to claim!`;
			}
                        // (REPLYING: Interacting with the Discord API to send out our description of what happened)
			interaction.reply({ content: replyContent, ephemeral: true });
                // (trimming some code here)
		} else {
			interaction.reply({ content: `There were no souls to be fetched.`, ephemeral: true });
		}
	}
},
```

Just like I did above, you should start by picking out what role each block of code is playing in the command in the Rendezvous pattern: Replying, Describing, Validating, or Solving (or Interfacing with the Discord API). Depending on the role, these lines of code may stay the same, while others (particularly Validating and Describing) will need to be rewritten heavily. I suggest starting with a brand new file and copying code over as appropriate.

### Starting From a New Blank File
In my new file, I will start with a skeleton of the typical Rendezvous command components:
```js
/**
 * Alias for the first generic type of the command.
 */
type T1 = string;

/**
 * Status codes specific to this command.
 */
enum _FetchSpecificStatus {

}

/**
 * Union of specific and generic status codes.
 */
type FetchStatus = OutcomeStatus;

/**
 * Union of specific and generic outcomes.
 */
type FetchOutcome = Outcome<T1>;

/**
 * Parameters for the solver function, as well as the "S" generic type.
 */
interface FetchSolverParams {
    
}

/**
 * Performs the entire fetch process
 * @param params The parameters object for the solver function.
 * @returns A FetchOutcome Promise, in all cases.
 */
const fetchSolver = async (params: FetchSolverParams): Promise<FetchOutcome> => {

};

const fetchSlashCommandValidator = async (interaction: LimitedCommandInteraction): Promise<FetchSolverParams | OptionValidationErrorOutcome<T1>> => {

};

const fetchSlashCommandDescriptions = new Map<FetchStatus, (o: FetchOutcome) => SlashCommandDescribedOutcome>([

]);

const FetchCommand = new SimpleRendezvousSlashCommand<FetchOutcome, FetchSolverParams, T1, FetchStatus>(
    new SlashCommandBuilder()
        .setName('fetch')
        .setDescription('Fetches a soul.') as SlashCommandBuilder,
    fetchSlashCommandDescriptions,
    fetchSlashCommandValidator,
    fetchSolver
);

export default FetchCommand;
```

If you're using TypeScript (as I am in this conversion example), this is very common boilerplate you'll want to include. Once we add bodies to these methods (and definitions for the types), we'll have everything our `SimpleRendezvousSlashCommand` needs to run, because it handles Replying totally and makes writing Validating and Describing a low-code process.

Looking back at the original command code, we call tell Solving requires the following information. Note that we're focusing on the non-derived information: for example, not the full documents pulled from the database, but the IDs which we use to know WHAT to pull.
* guildId: where the command was used
* userId: by whom the command was used
* timestamp: technically could be generated within the solver, but let's say we track this prior to any validating/etc. so the user doesn't get screwed over if there's lag on our end