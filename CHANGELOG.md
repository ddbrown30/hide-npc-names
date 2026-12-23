# Changelog

## 1.4.3
* Fixed replacement so that it doesn't treat the numbers as a separate term to replace
* Improved target handling in swade and CoC
* Fixed replacement when the token name is different than the actor

## 1.4.2

* Fixed an error when an unlinked token's actor is deleted
* Updated the actor form to AppV2

## 1.4.1

* Fixed double header option in dnd5e

## 1.4.0

* Added a hook after updating the chat message

## 1.3.4

* Fixed error when there is no speaker actor

## 1.3.3

* Fixed icon appearing on player actors

## 1.3.2

* Fixed multiple icons appearing with targets
* Targets no longer hide on GMs

## 1.3.1

* Fixed an error when targets is undefined

## 1.3.0

* Added system specific replacement of other actors within cards

## 1.2.4

* Fixed header button missing in AppV2

## 1.2.3

* Added a hacky name check to prevent an issue with the dnd5e DataModel

## 1.2.2

* Fixed an issue with hidden combatants

## 1.2.1

* Fixed a bug where the icon was being added multiple times on the actors tab

## 1.2.0

* Exposed getReplacementInfo to the API

## 1.1.6

* Reworked the replacement name to properly support tokens with manually changed names. As a consequence, prefixes (i.e. Prepend Random Adjective) will no longer be visible when the name is hidden. Suffixes (i.e. Append Incrementing Number) still work.

## 1.1.5

* We now default to the chat message alias when showing the name on a chat card. This should keep it more in line with default Foundry behaviour

## 1.1.4

* Adjusted the positioning of the button on the actor directory to support long names

## 1.1.3

* Fixed an error when the token does not have an actor

## 1.1.2

* Reworked the GM token name drawing so that it doesn't actually change the name for the GM

## 1.1.1

* Updated Italian localization (GregoryWarn)

## 1.1.0

* Added a show/hide button to the Token HUD

## 1.0.3

* Fixed a couple bugs around prepend/append names

## 1.0.2

* Fixed an error when creating a chat message with no token or actor

## 1.0.1

* Fixed missing css file in the release

## 1.0.0

* Updated to v13

## 0.8.4

* Changing the show on tab option no longer requires a reload

## 0.8.3

* Fixed an error when creating a chat message without a token

## 0.8.2

* Fixed error on players when creating a new chat message

## 0.8.1

* Fixed Token Action HUD error
* Fixed and updated Italian localization (GregoryWarn)

## 0.8.0

* Added Token Action HUD support
* Fixed a bug when Show on Actors Tab was disabled

## 0.7.0

* The replacement state and toggling is now done globally based on the base actor i.e. it is no longer possible to toggle individual tokens
* Added an option to add the toggle buttons in the Actors Tab
* Fixed a bug where the name in the chat card was ending up with the hidden suffix

## 0.6.0

* Replacement now keeps the append/prepend values
* Properly remove flags when clearing overrides

## 0.5.1

* Fixed bad refresh call when updating the token document

## 0.5.0

* Added a setting to change the token name suffix
* Added Italian (GregoryWarn)
* Fixed the token name suffix showing up for players

## 0.4.0

* The GM now adds "(Hidden)" to the end of token names when the name is hidden

## 0.3.2

* Potential fix for another null error

## 0.3.1

* Fixed a crash when summoning a creature in dnd5e

## 0.3.0

* Added support for dnd5e combat tracker groups

## 0.2.0

* We now also replace token names

## 0.1.0

* Initial release
