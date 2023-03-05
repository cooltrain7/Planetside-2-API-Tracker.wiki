<p align="center">
  <img width="840" height="134" src="https://raw.githubusercontent.com/cooltrain7/Planetside-2-API-Tracker/master/Misc/Assets/PS2Logo_2048.png">
</p>


Welcome to the Tracker Wiki, the current purpose of this wiki is for Census Stream Event documentation.

For those looking for a more general guide on the Planetside Census I thoroughly recommend a reading of the following;
* [API Primer by Leonhard](https://github.com/leonhard-s/auraxium/wiki/Census-API-Primer) - An updated version of the of the old official DBG documentation.

# Streaming Events

### Event Types
There are two possible types of stream events

* **Character** - _Character events are fired per character subscription or all characters if "all" is provided._
* **World** - _World events are fired per world subscription._

### All Events

| Name | Event Type | Description |
| --- | --- | --- |
| [AchievementEarned](https://github.com/cooltrain7/Planetside-2-API-Tracker/wiki/Stream:AchievementEarned) | Character | A character has earned an achievement (Ribbon/Medal/Mission) |
| [BattleRankUp](https://github.com/cooltrain7/Planetside-2-API-Tracker/wiki/Stream:BattleRankUp) | Character | A character has increased in battle rank |
| [Death](https://github.com/cooltrain7/Planetside-2-API-Tracker/wiki/Stream:Death) | Character | A character has died |
| GainExperience | Character | A character has earned a tick of experience |
| [ItemAdded](https://github.com/cooltrain7/Planetside-2-API-Tracker/wiki/Stream:ItemAdded) | Character | An item has changed state within an inventory |
| SkillAdded | Character | A character has been granted a skill/certification |
| PlayerFacilityCapture | Character| A character has taken part in capturing a facility |
| PlayerFacilityDefend | Character | A character has taken part in defending a facility |
| VehicleDestroy | Character | A Vehicle has been destroyed |
| ContinentLock | World | A continent has locked |
| ContinentUnlock | World | Never implemented |
| MetagameEvent | World | A MetaGameEvent (Alert/Outfit War) has changed state |
| FacilityControl | World | A facility has changed state |
| PlayerLogin | Both | A character has logged in |
| PlayerLogout | Both | A character has logged out |