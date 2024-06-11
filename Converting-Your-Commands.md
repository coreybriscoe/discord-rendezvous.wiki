# Converting Your Commands
This describes how you can adapt your existing Discord bot slash commands to the preferred Rendezvous command style. This will inevitably be an idiosyncratic process, but you can follow by example to learn what to look out for.

## Follow by Real Example: /fetch from Condemned Souls
`/fetch` is one of the main ways users interact with Condemned Souls. The use-case is that users will earn XP by using /fetch as soon as they can once a bot appears and haunts the voice channel. Here are some of the quirks of this command:
* Simple from the user's perspective: no options to fill in
* Some things can prevent the command from completing which we need to check, but not that much
* Considerable backend code to actually execute the command
* User feedback is quite involved: If it works, there is a full breakdown of XP earned; if it fails, there are a few different error messages that can appear.
* User feedback is sent in the form of a traditional message, not an embed, and there are no buttons, caching, etc.

### Existing Code
Here is the code for the command in plain JavaScript we're starting with. Like a lot of Discord command code that doesn't use Rendezvous, it's quite messy, but I've trimmed some things for the sake of learning. I call out what to pay attention to with `// (comments surrounded in parentheses)`:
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
		// (trimming some more Validating checks that were here)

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
// Alias for the generic types of the command
// This is a more advanced setting, most of the time you just set T1 and T2 to string
type T1 = string;
type T2 = string;

// Status codes specific to this command.
enum FetchSpecificStatus {
   // TODO
}

// Union of specific and generic status codes from the discord-rendezvous library
type FetchStatus = OutcomeStatus;

// Union of specific and generic outcomes.
type FetchOutcome = Outcome<T1, T2, /* our specific outcome types will go here */>;

// Parameters for the solver function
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

If you're using TypeScript (as I am in this conversion example), this is very common boilerplate you'll want to include. Once we flesh everything out, we'll have everything our `SimpleRendezvousSlashCommand` needs to run, because it handles Replying totally and makes writing Validating and Describing a low-code process.

### solverParams

Looking back at the original command code, we call tell Solving requires the following information. Note that we're focusing on the non-derived information: for example, not the full documents pulled from the database, but the IDs which we use to know WHAT to pull.
* `guildId`: where the command was used
* `userId`: by whom the command was used
* `timestamp`: technically could be generated within the solver, but let's say we track this prior to any validating/etc. so the user doesn't get screwed over if there's lag on our end. We need the timestamp to know if they used to command fast enough to earn XP.

This is exactly what we use for our `FetchSolverParams`, because this is all we need to get everything else along the way and fully execute the command:
```js
interface FetchSolverParams {
    guildId: string;
    userId: string;
    timestamp: Date;
}
```

### Statuses and Outcomes

Now let's think about outcomes and statuses: how can this command go wrong and go right, and what would we tell the user in these different circumstances?
* Success: they timed their fetch correctly and earned some points
    * Tell them how many points and why
    * Tell them if they can dethrone the user who currently is the Condemned Soul
* Fail: they already used /fetch for this haunting
* Fail: there is no haunting
* Fail: they are the one who is the Condemned Soul so they can't use /fetch as a game rule
* (Other non-fail outcomes for miscellaneous game rule reasons, but I'm trimming for brevity)
* Fail: the game hasn't begun in the server yet (there is no DB record to pull)

So, in our example, there's one success category, several fail categories based on game rules, and one (or maybe more) fail categories for logistical reasons. Rendezvous provides some basic Outcomes and Statuses we are welcome and encouraged to use as a convenience, while we can also create as many custom ones as we want. Let's decide on these:
```js
enum FetchSpecificStatus {
    SUCCESS_DETAILS,
    FAIL_ALREADY_FETCHED,
    FAIL_NO_HAUNT,
    FAIL_IS_CONDEMNED,
    SUCCESS_FOOLED, // one of the other miscellaneous non-fail outcomes mentioned earlier
}

/* From the discord-rendezvous library code's reusable basic outcome statuses: */
enum OutcomeStatus {
    SUCCESS, // generic success <-- can't use this because we want to include additional data for the success response
    SUCCESS_MONO, // success with one datapoint <--|
    SUCCESS_DUO, // success with two datapoints <--^--- won't use, just one or two fields won't cut it for what we want to tell the user
    FAIL = 'FAIL', // generic failure <-- ideally won't use, since we have multiple kinds of failure so this would be ambiguous. Same with some other FAILs
    FAIL_VALIDATION, // premature failure due to validation error <-- no, we prefer to leave these for Validation constraints specifically
    FAIL_DNE_MONO, // nonexistence failure with one datapoint, indicating that the target does not exist <-- possible choice for when there is no DB record, but not preferred by library conventions
    /* others are irrelevant and omitted */
}
/* back to fetch.ts */

type FetchStatus = FetchSpecificStatus | OutcomeStatus; // union of specific and basic status codes

// The outcome format for the specific status codes:
type FetchSuccessDetailsOutcome = {
    status: FetchSpecificStatus.SUCCESS_DETAILS,
    body: {
        soul: Soul; // what they fetched: an object with details like the base XP value, rarity, name, etc.
        experience: { // We don't want our Describer in charge of any math
            sum: number;
            multipliers: string[]; // The list of things like '🕐 **First fetch!** *x2 XP*', etc.
            oldXP: number;
        };
        specialMessages: string[]; // whatever else we want to show
    },
}

type FetchFailAlreadyFetchedOutcome = {
    status: FetchSpecificStatus.FAIL_ALREADY_FETCHED,
    body: {}, // or something TS-compliant and technically more correct like Record<string, never>
}

type FetchFailNoHauntOutcome = {
    status: FetchSpecificStatus.FAIL_NO_HAUNT,
    body: {},
}

type FetchFailIsCondemnedOutcome = {
    status: FetchSpecificStatus.FAIL_IS_CONDEMNED,
    body: {},
}

// Union of specific and generic outcomes
type FetchOutcome = Outcome<T1, T2, FetchSuccessDetailsOutcome | FetchFailAlreadyFetchedOutcome | FetchFailNoHauntOutcome | FetchFailIsCondemnedOutcome>;
```
Great, but notice that the three custom fails don't supply any additional data beyond their unique Status. Therefore, it would be better to combine them into one Outcome that can be discriminated by the status later:
```js
type FetchFailOutcome = {
    status: FetchSpecificStatus.FAIL_ALREADY_FETCHED | FetchSpecificStatus.FAIL_NO_HAUNT | FetchSpecificStatus.FAIL_IS_CONDEMNED,
    body: {},
}

// update this accordingly
type FetchOutcome = Outcome<T1, T2, FetchSuccessDetailsOutcome | FetchFailOutcome>;
```
The logistical-issues-type problems like no existing DB record for the server will be left to Validation to detect.

### Descriptions
Whether the command results in a custom success/fail outcome, built-in outcome, or validation error outcome, we want to tell the user what happened in a useful way. We are in charge of writing description formats for all our custom outcomes, and while we could leave it to discord-rendezvous to format the descriptions for us for the built-in outcome types, we'll give descriptions for all the possible outcomes we decided upon earlier.

Keep in mind, we are keeping the information packaged in an outcome as low-level as reasonably possible. For example, we know we want /fetch to show an XP bar depicting the progress to the next level, but we prefer a separation of concerns here and leave the translation from numerical XP to an ASCII XP bar string to the Describer steps. Thus, descriptions can be low-code in the simple cases while also allowing such power when appropriate. We do have these kinds of simple cases, too, which makes /fetch a good example: the three game-rule-based failures are going to show the exact same message every time they occur. We'd write the descriptions as follows, in whatever order we prefer:
```js
const fetchSlashCommandDescriptions = new Map<FetchStatus, (o: FetchOutcome) => SlashCommandDescribedOutcome>([
    [FetchSpecificStatus.SUCCESS_DETAILS, (o: FetchOutcome) => ({
        // This formatting method calls all of the XP bar, level-ups achieved, etc. functions, iteratively creates the message string
        userMessage: formatFetchSuccessDetailsOutcome((o as FetchSuccessDetailsOutcome).body), ephemeral: true,
    })],
    // Once again, notice these three use the same message every time
    [FetchSpecificStatus.FAIL_ALREADY_FETCHED, (_o: FetchOutcome) => ({
        userMessage: 'You\'ve already fetched the soul from this haunting.', ephemeral: true,
    })],
    [FetchSpecificStatus.FAIL_NO_HAUNT, (_o: FetchOutcome) => ({
        userMessage: 'There were no souls to be fetched.', ephemeral: true,
    })],
    [FetchSpecificStatus.FAIL_IS_CONDEMNED, (_o: FetchOutcome) => ({
        userMessage: 'Try as you might, you cannot fetch a soul while you yourself are condemned.', ephemeral: true,
    })],
    // Meanwhile, this does a small amount of formatting inline, which is totally allowed
    [FetchSpecificStatus.SUCCESS_FOOLED, (o: FetchOutcome) => ({
        userMessage: `🃏 You were fooled into fetching a soul summoned by <@${(o as FetchSuccessFooledOutcome).body.condemnedMemberId}>!\nYou've been fooled **${(o as FetchSuccessFooledOutcome).body.wasFooledCount}** times.`, ephemeral: true,
    })],
    // Discriminating validation errors based on the category of the failed constraint (which we haven't done yet)
    // In all validation error descriptions you'll need to throw in a final else branch
    [OutcomeStatus.FAIL_VALIDATION, (o: FetchOutcome) => {
        // Now we're fully in code and not just string interpolation in an object, which is preferred with conditionals, etc.
        const oBody = (o as OptionValidationErrorOutcome<T1>).body;
        if (oBody.constraint.category === OptionValidationErrorStatus.OPTION_DNE) return ({
            userMessage: 'The bot has not been setup yet.\n\nTell an admin to use /guildjoin first!', ephemeral: true,
        });
        else return ({
            userMessage: `❌ This command failed unexpectedly due to a validation error.`, ephemeral: true,
        });
    }],
    // No sort of "else" construct is needed here, the library will use the default descriptions if none of these match
]);
```