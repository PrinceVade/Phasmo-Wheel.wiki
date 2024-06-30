A short intro to the commands page
***

## Difficulty
Type: Command
Description: Randomly chooses and prints a difficulty to play.
Parameters: None

Data:
| Numerical Value | Name |
| --- | --- |
| 1 | Amateur
| 2 | Intermediate
| 3 | Professional
| 4 | Nightmare
| 5 | Insanity

Results:
Prints 1 of the above difficulties.

## Election
Type: Group
Description: Manage elections.
Parameters: N/A

### Start
Type: Subcommand
Description: Starts an election with the specified parameters.
Parameters: votes, purpose

Data:
None

Results:
Prints the ID of the created election.

### End
Type: Subcommand
Description: Ends the election with the specified ID.
Parameters: id

Data:
None

Results:
Prints the results of the indicated election.

## Mode
Type: Command
Description: Randomly chooses and prints a gamemode to play.
Parameters: None

Data:
| ID | Name | Description | Disabled? |
| --- | --- | --- | --- |
| 1 | Standard | Everyone runs the !spin command (DM the bot) and receive a random trait and banned item.\nThe next round, you must adhere to the trait and not bring or use your banned item.\n\nIf your trait has a "completion" condition: you may !bonus if you complete it successfully.\nIf not, you must !punish yourself.\n\nIf the team completes 3/4 objectives - congratulations! Everyone must vote for an MVP to !bonus.\nIn the event of a tie, play ring toss - the highest score wins.\n\nIf the team does NOT guess the ghost correctly, everyone most vote for an LVP to !punish.\nIn the event of a tie, play ring toss - the lowest score loses. | `False` |
| 2 | Shared | In a public channel, roll the !trait command to receive a random trait.\nThe next round, this trait applies to the entire team.\n\nIn a DM to the bot, run the !item <trait> command in order to get a compatible banned item.\n\nSome traits have "Shared" modifiers, indicating that gameplay is different when playing in "Shared" mode.\nIf the trait has a "complete" condition (and no "Shared" overwrite) only 1 person is able to complete it successfully.\nWhoever does: may receive a !bonus. Everyone else must !punish for the next round.\n\nIf the team guesses the ghost correctly - congratulations! Everyone must vote for an MVP to !bonus.\nIn the event of a tie, another election is held for ONLY the tied participants.\n\nThe MVP then chooses an LVP to receive a !punish. | `False` |
| 3 | Lone Wolf | This mode uses the standard rule set: use "!rules standard" in order to refresh your memory.\n\nAdditionally, all players are on their own. They must work and identify the ghost at their own peril without the help from others.\nWhatever help the players give each other is up to an individual's discretion.\n\nAny who guess the ghost correctly receive a !bonus and a !punish for the opposite. | `False` |
| 4 | Guessing Game | This mode uses the standard rule set: use "!rules standard" in order to refresh your memory.\n\nAdditionally, everyone must attempt to hide their trait as best as possible.\nAt the end of the round, all players guess the other 3 players traits.\n\nIf any 1 player gets 2 traits correct, they receive a !bonus.\nIf any player has their trait guessed correctly, they receive a !punish. | `False` |
| 5 | Group | In a public channel, roll the !group command to receive a random group trait.\nWith the rolled trait, everyone must be randomly assigned or the team must deliberate for the optimal assignments.\n\nThe size of the team is the upper limit of the list, throw away any outside that.\n(e.g. 3 player team only uses the first 3 in the list. CANNOT choose #1, #2, and #4.)\n\nIdentifying the ghost is only the start. ALL objectives must be completed.\nThe bonus or punishment applies to the entire team. Work together! | `False` |

Results:
Prints 1 of the above modes.

## Trait
Type: Command
Description: 
Parameters: requested_mode

Data:
| Name | Valid Modes | Description | Disabled? |
| --- | --- | --- | --- |
| Anti-Vax | Standard, Guessing Game | This player doesn't believe in medicine. They cannot take Sanity medication during the whole mission. | `False` |
| Archaeologist | Standard, Guessing Game | Without telling the team, this player must find the bone as a priority. They cannot do anything until they take a successful picture of it and pick it up.\nComplete Condition: Take a photo of the bone and pick it up. | `False` |
| Asthmatic | Standard, Guessing Game | This player cannot use the Incense due to their weak lungs and must stay away from any other player that uses the Incense. | `False` |
| Atmospheric | Standard | This player can ONLY use firelights and igniters for lights. NO FLASHLIGHTS! | `False` |
| Audiophile | Standard, Guessing Game | This player must have the Parabolic Microphone in their inventory at ALL TIMES. | `False` |
| Back Pain | Standard, Guessing Game | This player must be crouched AT ALL TIMES after the van door is opened. | `False` |
| Bard | Standard, Guessing Game | This player must be singing everything they say AT ALL TIMES. | `False` |
| Butter Fingers | Standard | This player sweats in stressful situations... When they experience a Ghost Event, they must drop what ever item is in their hand out of fear. Thanks to this, the item is now "broken" and can't be used anymore by anyone in the round. | `False` |
| Chatterbox | Standard, Guessing Game | This player must have their radio on AT ALL TIMES. No proximity chat is allowed and they cannot turn off their radio when attempting to use the Spirit Box, Ouija Board, or generally talking to the ghost. | `False` |
| Cinematographer | Standard | This player is obsessed with the cameras. They cannot use another other items besides the Photo or Video Cameras. They're also the only person who can check the Cams in the Van. All other players are banned from viewing the Monitor in the van even after the person with this trait dies! | `False` |
| Claustrophobic | Standard, Guessing Game | This player does not like small tight spaces. Thanks to this, they can no longer hide in lockers or closets and can't use them as hiding spots. This also includes behind doors with small spaces! | `False` |
| Clumsy | Standard, Guessing Game | This player must drop ALL their items every time a hunt begins if they're inside of the building. If the player is outside when a hunts begins, they do not have to drop their items. | `False` |
| Collector | Standard, Guessing Game | This player find and place the cursed object in the van. The curse object must remain unused; if the object is the summoning circle, there must be a 3-star photo of it.\nComplete Condition: The cursed object is never used and in the van at the end of the mission. | `False` |
| Courteous | Standard | This player must close every door they pass through behind them. This includes during hunts! | `False` |
| Coward | Standard, Guessing Game | This player must immediately leave the building and stay in the van until the end of the next hunt whenever they experience a Ghost Event/Hunt. | `False` |
| Deaf | Standard, Guessing Game | This player must take off their headphones or make it to where they cannot hear the game. No sound is allowed for them. | `False` |
| Exorcist | Standard, Guessing Game | This priest must attempt to speak in sermons and exorcise the ghost after every ghost interaction. | `False` |
| Fact-Checker | Standard, Guessing Game | This player must only speak in facts. All sentences must be facts and confirmable. | `False` |
| Flasher | Standard, Guessing Game | This player's flashlight is malfunctioning. They must keep their flashlight off for the majority of the game while only flicking it on sporadically during the round. They CANNOT keep it on for more than two seconds! | `False` |
| Forgetful | Standard | This player has forgotten three random equipment items back at the lobby. These items have been banned and cannot be used during the mission. | `False` |
| Ghost Bait | Standard | This player just wants to hug the ghost. They must die by the ghost first.\nComplete Condition: Be the first person to die. | `False` |
| Goblin | Standard, Guessing Game | This player LOVES shinies. Anytime another player drops an item, they must attempt to steal it and take it to their hiding place. They cannot use the hidden items. Don't tell anyone where your stash is!\nComplete Condition: 3 items are hidden in 1 place upon leaving.\nExtra: If another player finds your stash at any point, you must !punish yourself.\n\nBanned items do not apply to hiding items. | `False` |
| Helicopter Parent | Standard, Guessing Game | This player rolls a D3 to choose who test their parenting skills on. They must ensure their child is safe and well-hydrated during the round. They cannot leave their child's side.\nCompelte Condition: The round ends with child alive.\nExtra: If you sacrifice yourself for your child get a !bonus. | `False` |
| Hide and Seek | Standard | After the ghost is identified, announce your trait and the rest of the team can't look at the map in the van. Once you're hidden, all the other players must seek you. They must be found by a living player without the help of the dead.\nComplete Condition: A player dies while searching for you - or finds you during a hunt.\nExtra: If all players die searching for you, take home an extra !bonus | `True` |
| Inconsiderate | Standard | This player must leave every door they pass through open. This includes during hunts! | `False` |
| Influencer | 
| Inquisitive | 
| Intern | 
| KellyAnne | 
| Liar | 
| Limited Vocabulary | 
| Limp | 
| Loud Mouth | 
| Malfunction | 
| Malicious | 
| Marco Polo | 
| Mute | 
| Not-So-Bright | 
| OCD | 
| Opposite Day | 
| Paranoid | 
| Perceptive | 
| Pharmacist | 
| Pill Popper | 
| Polyglot | 
| Religious | 
| Rushed | 
| Sabotage | 
| Salty | 
| Scaredy Cat | 
| Shut-In | 
| Shy | 
| Skeptical | 
| Small Pockets | 
| Tea Party | 
| Unprepared | 
| Useless | 
| UV Expert | 
| Pinball Wizard | 

Results:
Prints 1 of the above traits.