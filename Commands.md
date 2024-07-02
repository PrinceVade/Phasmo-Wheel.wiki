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

## Item
Type: Command

Description: Randomly chooses an item to be used with the specified trait.

Parameters: requested_trait

Data:
| Item | Excluded from |
| --- | --- |
Crucifix            |        |
Cursed Object       |Sabotage|
D.O.T.S Projector   |        |
EMF Reader          |        |
Firelight           |        |
Flashlight          |        |
Ghost Writing Book  |        |
Head Gear           |        |
Igniter             |        |
Incense             |        |
Motion Sensor       |        |
Parabolic Microphone|        |
Photo Camera        |        |
Salt                |        |
Sanity Medication   |        |
Sound Sensor        |        |
Spirit Box          |        |
Thermometer         |        |
Tripod              |        |
UV Light            |        |
Video Camera        |        |

Results:
Prints 1 of the above items.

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

## Newgame
Type: Compound

Description: Randomly chooses a map, gamemode, and difficulty to play.

Parameters: None

Data: See Map, Mode, and Difficulty

Results:
Executes and Prints the results from the Map, Mode, and Difficulty commands.

## Spin
Type: Compound

Description: Randomly chooses a trait and compatible map for the specified gamemode.

Parameters: requested_mode

Data: See Trait and Item

Results:
Executes and Prints the results from the Trait and Item commands.

## Trait
Type: Command

Description: Randomly chooses and prints a trait to play with the specified gamemode.

Parameters: requested_mode

Data:
| Name | Valid Modes | Description | Disabled? |
| --- | --- | --- | --- |
Anti-Vax          |Standard     |This player doesn't believe in medicine. They cannot take Sanity medication during the whole mission.                                                                                                                                                          |`False`  |
Archaeologist     |Standard     |Without telling the team, this player must find the bone as a priority. They cannot do anything until they take a successful picture of it and pick it up.\nComplete Condition: Take a photo of the bone and pick it up.                                       |`False`  |
Asthmatic         |Standard     |This player cannot use the Incense due to their weak lungs and must stay away from any other player that uses the Incense.                                                                                                                                     |`False`  |
Atmospheric       |Standard     |This player can ONLY use firelights and igniters for lights. NO FLASHLIGHTS!                                                                                                                                                                                   |`False`  |
Audiophile        |Standard     |This player must have the Parabolic Microphone in their inventory at ALL TIMES.                                                                                                                                                                                |`False`  |
Back Pain         |Standard     |This player must be crouched AT ALL TIMES after the van door is opened.                                                                                                                                                                                        |`False`  |
Bard              |Standard     |This player must be singing everything they say AT ALL TIMES.                                                                                                                                                                                                  |`False`  |
Butter Fingers    |Standard     |This player sweats in stressful situations... When they experience a Ghost Event, they must drop what ever item is in their hand out of fear. Thanks to this, the item is now "broken" and can't be used anymore by anyone in the round.                       |`False`  |
Chatterbox        |Standard     |This player must have their radio on AT ALL TIMES. No proximity chat is allowed and they cannot turn off their radio when attempting to use the Spirit Box, Ouija Board, or generally talking to the ghost.                                                    |`False`  |
Cinematographer   |Standard     |This player is obsessed with the cameras. They cannot use another other items besides the Photo or Video Cameras. They're also the only person who can check the Cams in the Van. All other players are banned from viewing the Monitor in the van even after t|`False`  |
Claustrophobic    |Standard     |This player does not like small tight spaces. Thanks to this, they can no longer hide in lockers or closets and can't use them as hiding spots. This also includes behind doors with small spaces!                                                             |`False`  |
Clumsy            |Standard     |This player must drop ALL their items every time a hunt begins if they're inside of the building. If the player is outside when a hunts begins, they do not have to drop their items.                                                                          |`False`  |
Collector         |Standard     |This player find and place the cursed object in the van. The curse object must remain unused; if the object is the summoning circle, there must be a 3-star photo of it.\nComplete Condition: The cursed object is never used and in the van at the end of the |`False`  |
Courteous         |Standard     |This player must close every door they pass through behind them. This includes during hunts!                                                                                                                                                                   |`False`  |
Coward            |Standard     |This player must immediately leave the building and stay in the van until the end of the next hunt whenever they experience a Ghost Event/Hunt.                                                                                                                |`False`  |
Deaf              |Standard     |This player must take off their headphones or make it to where they cannot hear the game. No sound is allowed for them.                                                                                                                                        |`False`  |
Exorcist          |Standard     |This priest must attempt to speak in sermons and exorcise the ghost after every ghost interaction.                                                                                                                                                             |`False`  |
Fact-Checker      |Standard     |This player must only speak in facts. All sentences must be facts and confirmable.                                                                                                                                                                             |`False`  |
Flasher           |Standard     |This player's flashlight is malfunctioning. They must keep their flashlight off for the majority of the game while only flicking it on sporadically during the round. They CANNOT keep it on for more than two seconds!                                        |`False`  |
Forgetful         |Standard     |This player has forgotten three random equipment items back at the lobby. These items have been banned and cannot be used during the mission.                                                                                                                  |`False`  |
Ghost Bait        |Standard     |This player just wants to hug the ghost. They must die by the ghost first.\nComplete Condition: Be the first person to die.                                                                                                                                    |`False`  |
Goblin            |Standard     |This player LOVES shinies. Anytime another player drops an item, they must attempt to steal it and take it to their hiding place. They cannot use the hidden items. Don't tell anyone where your stash is!\nComplete Condition: 3 items are hidden in 1 place u|`False`  |
Helicopter Parent |Standard     |This player rolls a D3 to choose who test their parenting skills on. They must ensure their child is safe and well-hydrated during the round. They cannot leave their child's side.\nCompelte Condition: The round ends with child alive.\nExtra: If you sacrif|`False`  |
Hide and Seek     |Standard     |After the ghost is identified, announce your trait and the rest of the team can't look at the map in the van. Once you're hidden, all the other players must seek you. They must be found by a living player without the help of the dead.\nComplete Condition:|`True`  |
Inconsiderate     |Standard     |This player must leave every door they pass through open. This includes during hunts!                                                                                                                                                                          |`False`  |
Influencer        |Standard     |One week ago, you were at the cusp of 100k. A few more people and your dream would be realized.¶Late, on a Tuesday night, as you posted your last highly editted pool photo; you decided to check the insights on your profile growth.¶Nothing. Nothing for the|`False`  |
Inquisitive       |Standard     |This player must only speak in questions. They cannot say any normal statements.                                                                                                                                                                               |`False`  |
Intern            |Standard     |This player's goal is to make sure the ghost room has everything anyone ever could ever need. Ever. Bring all the equipment from the van into the ghost room. Ignore the banned item(s) when moving equipment into the ghost room. (Don't use them, though!)\nC|`False`  |
KellyAnne         |Standard     |This player maliciously wants the party to fail. They must lie and do whatever it takes to get the group to misidentify the ghost.\nComplete Condition: The ghost is guessed incorrectly and at least 1 evidence is wrong based on your malicious intent.      |`False`  |
Liar              |Standard     |This player must spin the wheel again and must perform the trait given. However, they cannot tell the others what the trait is. All other players must guess what trait this person was given at the end of the round.\nComplete Condition: Nobody guesses your|`False`  |
Limited Vocabulary|Standard     |This player can only speak in phrases containing 5 words. No more, no less. Every time they say something, it has to be EXACTLY 5 words.                                                                                                                       |`False`  |
Limp              |Standard     |This player has injured their legs from the last mission, therefore, they cannot sprint at all during the duration of the mission.                                                                                                                             |`False`  |
Loud Mouth        |Standard     |This player must always be yelling. Whether it's saying something to another player, or simply coaxing the ghost, they must always yell.                                                                                                                       |`False`  |
Malfunction       |Standard     |This player cannot communicate by their radio as it's malfunctioned for them. They can hear other players but cannot broadcast their own voice.                                                                                                                |`False`  |
Malicious         |Standard     |Mildly inconvenience the rest of the party. Don't let those pranks go too far!                                                                                                                                                                                 |`False`  |
Marco Polo        |Standard     |This player must randomly yell out, "Marco" with all other players REQUIRED to respond, "Polo." The goal of this player is to get one of their teammates killed to pass.\nComplete Condition: Get one of your teammates killed by calling out "Polo."\nExtra: I|`False`  |
Mute              |Standard     |This player cannot communicate using their voice. They must stay silent during the entire round.                                                                                                                                                               |`False`  |
Not-So-Bright     |Standard     |Baby lock them doors and turn the lights down low: Turn off the lights, turn off (or lower brightness) on your monitors, lower the game's brightness to as low as possible and get Hunting.\nNo light usage of any kind for you!                               |`False`  |
OCD               |Standard     |This player is OCD - anytime they are turning anything on or off - they must do it 3 times.                                                                                                                                                                    |`False`  |
Opposite Day      |Standard     |You must answer questions incorrectly (even when dead and communicating with living people).\nAfter a question is asked, you must maintain your answer. (In other words, no answering a question and then making a statement to retract it).                   |`False`  |
Paranoid          |Standard     |This player cannot hide in the same place more than once.                                                                                                                                                                                                      |`False`  |
Perceptive        |Standard     |This player must only use their eyes and ears to find and locate the ghost room. They are not allowed to use any of the evidence gathering equipment until the room is identified.                                                                             |`False`  |
Pharmacist        |Standard     |This player went to college and is gonna use their degree, damn it! They're the only person who is allowed to use Sanity medication or check the Sanity board.\nThey may give other players Sanity medication (bypass banned items) at will but may not take an|`False`  |
Pill Popper       |Standard     |This player is addicted to pills and LOVES it. They must attempt to consume all of the Sanity medication without getting caught. This mission MUST have 4 Sanity medication.\nThere is a 1 minute cooldown between consuming pills.\nComplete Condition: Consum|`False`  |
Polyglot          |Standard     |This player cannot speak in the primary language of the group. No easy derivatives/dialects either! (Pig Latin, etc.)                                                                                                                                          |`False`  |
Religious         |Standard     |This player cannot be in the same room as any of the Cursed Items and must have the Crucifix on them at all times. If the ghost is found to be a Demon or if the Crucifix glows full red in the players hand, they must leave immediately and stay in the van f|`False`  |
Rushed            |Standard     |This player must act as if they're in a rush to get the mission finished as fast as possible cause they are petrified of ghosts.                                                                                                                               |`False`  |
Sabotage          |Standard     |This player must find the Cursed Item that spawns on the map. Once found, they must use it in its entirety until the item breaks or is used up. Only until this happens, they can help identify the ghost.\nComplete Condition: The cursed object is used to co|`False`  |
Salty             |Standard     |All the flavors in the game and this player has to be salty. Everytime the ghost or another player says or does something that upsets them, they must drop a pile of salt at their feet.                                                                       |`False`  |
Scaredy Cat       |Standard     |This player doesn't like to be alone at all when they're inside. They must always accompany someone else on the mission. If their companion dies, they must stay in place until another person comes out and gets them. If they're the last player alive on the|`False`  |
Shut-In           |Standard     |This player likes being inside. Once they've entered the building, they must stay inside until the ghost type has been found as well as completing the two needed objectives. Once found, they can leave.                                                      |`False`  |
Shy               |Standard     |This player does not want to talk to the ghost. They are not allowed to talk to the ghost, say the ghost's name, any trigger words/phrases, or use the Spirit Box/Ouija Board/Parabolic Mic.                                                                   |`False`  |
Skeptical         |Standard     |You don't believe in ghosts. You cannot provide an opinion as to what the ghost is, but can provide evidence when found.\nThere must be a logical explanation to this!                                                                                         |`False`  |
Small Pockets     |Standard     |This player decided to wear skinny jeans... They can only carry two items MAXIMUM!                                                                                                                                                                             |`False`  |
Tea Party         |Standard     |The refined and quiet life is the life for this player. They simply MUST have a tea party before beginning to hunt the ghost.\nGo around the map and find 3 guests (technically any objects but try and make them as anthropomorphic as possible) and set up a |`False`  |
Unprepared        |Standard     |This player must run into the building with no items as soon as the truck door opens. in order to become useful and begin using items, they must experience a ghost event or hunt.                                                                             |`False`  |
Useless           |Standard     |This player cannot use any main evidence gathering equipment during the whole mission. Thermometer, Spirit Box, EMF Reader, UV Flashlight, Video Camera, Photo Camera, D.O.T.S. Projector.                                                                     |`False`  |
UV Expert         |Standard     |This player can only use the UV Light for light. Nothing else.                                                                                                                                                                                                 |`False`  |
Anti-Vax          |Guessing Game|This player doesn't believe in medicine. They cannot take Sanity medication during the whole mission.                                                                                                                                                          |`False`  |
Archaeologist     |Guessing Game|Without telling the team, this player must find the bone as a priority. They cannot do anything until they take a successful picture of it and pick it up.\nComplete Condition: Take a photo of the bone and pick it up.                                       |`False`  |
Asthmatic         |Guessing Game|This player cannot use the Incense due to their weak lungs and must stay away from any other player that uses the Incense.                                                                                                                                     |`False`  |
Audiophile        |Guessing Game|This player must have the Parabolic Microphone in their inventory at ALL TIMES.                                                                                                                                                                                |`False`  |
Back Pain         |Guessing Game|This player must be crouched AT ALL TIMES after the van door is opened.                                                                                                                                                                                        |`False`  |
Bard              |Guessing Game|This player must be singing everything they say AT ALL TIMES.                                                                                                                                                                                                  |`False`  |
Chatterbox        |Guessing Game|This player must have their radio on AT ALL TIMES. No proximity chat is allowed and they cannot turn off their radio when attempting to use the Spirit Box, Ouija Board, or generally talking to the ghost.                                                    |`False`  |
Claustrophobic    |Guessing Game|This player does not like small tight spaces. Thanks to this, they can no longer hide in lockers or closets and can't use them as hiding spots. This also includes behind doors with small spaces!                                                             |`False`  |
Clumsy            |Guessing Game|This player must drop ALL their items every time a hunt begins if they're inside of the building. If the player is outside when a hunts begins, they do not have to drop their items.                                                                          |`False`  |
Collector         |Guessing Game|This player find and place the cursed object in the van. The curse object must remain unused; if the object is the summoning circle, there must be a 3-star photo of it.\nComplete Condition: The cursed object is never used and in the van at the end of the |`False`  |
Coward            |Guessing Game|This player must immediately leave the building and stay in the van until the end of the next hunt whenever they experience a Ghost Event/Hunt.                                                                                                                |`False`  |
Deaf              |Guessing Game|This player must take off their headphones or make it to where they cannot hear the game. No sound is allowed for them.                                                                                                                                        |`False`  |
Exorcist          |Guessing Game|This priest must attempt to speak in sermons and exorcise the ghost after every ghost interaction.                                                                                                                                                             |`False`  |
Fact-Checker      |Guessing Game|This player must only speak in facts. All sentences must be facts and confirmable.                                                                                                                                                                             |`False`  |
Flasher           |Guessing Game|This player's flashlight is malfunctioning. They must keep their flashlight off for the majority of the game while only flicking it on sporadically during the round. They CANNOT keep it on for more than two seconds!                                        |`False`  |
Goblin            |Guessing Game|This player LOVES shinies. Anytime another player drops an item, they must attempt to steal it and take it to their hiding place. They cannot use the hidden items. Don't tell anyone where your stash is!\nComplete Condition: 3 items are hidden in 1 place u|`False`  |
Helicopter Parent |Guessing Game|This player rolls a D3 to choose who test their parenting skills on. They must ensure their child is safe and well-hydrated during the round. They cannot leave their child's side.\nCompelte Condition: The round ends with child alive.\nExtra: If you sacrif|`False`  |
Influencer        |Guessing Game|One week ago, you were at the cusp of 100k. A few more people and your dream would be realized.¶Late, on a Tuesday night, as you posted your last highly editted pool photo; you decided to check the insights on your profile growth.¶Nothing. Nothing for the|`False`  |
Inquisitive       |Guessing Game|This player must only speak in questions. They cannot say any normal statements.                                                                                                                                                                               |`False`  |
KellyAnne         |Guessing Game|This player maliciously wants the party to fail. They must lie and do whatever it takes to get the group to misidentify the ghost.\nComplete Condition: The ghost is guessed incorrectly and at least 1 evidence is wrong based on your malicious intent.      |`False`  |
Limited Vocabulary|Guessing Game|This player can only speak in phrases containing 5 words. No more, no less. Every time they say something, it has to be EXACTLY 5 words.                                                                                                                       |`False`  |
Limp              |Guessing Game|This player has injured their legs from the last mission, therefore, they cannot sprint at all during the duration of the mission.                                                                                                                             |`False`  |
Malfunction       |Guessing Game|This player cannot communicate by their radio as it's malfunctioned for them. They can hear other players but cannot broadcast their own voice.                                                                                                                |`False`  |
Malicious         |Guessing Game|Mildly inconvenience the rest of the party. Don't let those pranks go too far!                                                                                                                                                                                 |`False`  |
Mute              |Guessing Game|This player cannot communicate using their voice. They must stay silent during the entire round.                                                                                                                                                               |`False`  |
Not-So-Bright     |Guessing Game|Baby lock them doors and turn the lights down low: Turn off the lights, turn off (or lower brightness) on your monitors, lower the game's brightness to as low as possible and get Hunting.\nNo light usage of any kind for you!                               |`False`  |
OCD               |Guessing Game|This player is OCD - anytime they are turning anything on or off - they must do it 3 times.                                                                                                                                                                    |`False`  |
Opposite Day      |Guessing Game|You must answer questions incorrectly (even when dead and communicating with living people).\nAfter a question is asked, you must maintain your answer. (In other words, no answering a question and then making a statement to retract it).                   |`False`  |
Paranoid          |Guessing Game|This player cannot hide in the same place more than once.                                                                                                                                                                                                      |`False`  |
Perceptive        |Guessing Game|This player must only use their eyes and ears to find and locate the ghost room. They are not allowed to use any of the evidence gathering equipment until the room is identified.                                                                             |`False`  |
Pill Popper       |Guessing Game|This player is addicted to pills and LOVES it. They must attempt to consume all of the Sanity medication without getting caught. This mission MUST have 4 Sanity medication.\nThere is a 1 minute cooldown between consuming pills.\nComplete Condition: Consum|`False`  |
Religious         |Guessing Game|This player cannot be in the same room as any of the Cursed Items and must have the Crucifix on them at all times. If the ghost is found to be a Demon or if the Crucifix glows full red in the players hand, they must leave immediately and stay in the van f|`False`  |
Rushed            |Guessing Game|This player must act as if they're in a rush to get the mission finished as fast as possible cause they are petrified of ghosts.                                                                                                                               |`False`  |
Salty             |Guessing Game|All the flavors in the game and this player has to be salty. Everytime the ghost or another player says or does something that upsets them, they must drop a pile of salt at their feet.                                                                       |`False`  |
Shut-In           |Guessing Game|This player likes being inside. Once they've entered the building, they must stay inside until the ghost type has been found as well as completing the two needed objectives. Once found, they can leave.                                                      |`False`  |
Shy               |Guessing Game|This player does not want to talk to the ghost. They are not allowed to talk to the ghost, say the ghost's name, any trigger words/phrases, or use the Spirit Box/Ouija Board/Parabolic Mic.                                                                   |`False`  |
Skeptical         |Guessing Game|You don't believe in ghosts. You cannot provide an opinion as to what the ghost is, but can provide evidence when found.\nThere must be a logical explanation to this!                                                                                         |`False`  |
Small Pockets     |Guessing Game|This player decided to wear skinny jeans... They can only carry two items MAXIMUM!                                                                                                                                                                             |`False`  |
Unprepared        |Guessing Game|This player must run into the building with no items as soon as the truck door opens. in order to become useful and begin using items, they must experience a ghost event or hunt.                                                                             |`False`  |
Useless           |Guessing Game|This player cannot use any main evidence gathering equipment during the whole mission. Thermometer, Spirit Box, EMF Reader, UV Flashlight, Video Camera, Photo Camera, D.O.T.S. Projector.                                                                     |`False`  |
Pinball Wizard    |Group        |Together, you form the Pinball Wizard: A deaf, dumb, blind kid.¶1. Deaf¶2. Useless¶3. Not-So-Bright¶4. Malicious¶¶You sure play a mean pinball!                                                                                                                |`False`  |

Results:
Prints 1 of the above traits.