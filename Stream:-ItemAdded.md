# ItemAdded
Despite its name `ItemAdded` is an event that has a wide range of possible contexts.

## Payload Content

As with all Census payloads all types are given as strings, and can be converted to the following base types.

| Name | Type | Description |
| --- | --- | --- |
| character_id | uint_64 | The character who trigged the event |
| event_name | string | The name of the Payload, i.e ItemAdded |
| item_count | uint_32 | The quantity of items effected |
| item_id | uint_32 | The id of the item thats added/removed |
| timestamp | uint_64 | The UTC unix timestamp the event triggered|
| world_id |  uint_32| The World (Server) the event was triggered from |
| zone_id | uint_32 | The Zone (Continent) the event was triggered from |

## Contexts
| | | |
| --- | --- | --- |
| ScriptAddItem | SkillGrantItemLine | SkillGrantItem  
| ReprocessAllSkillItemGrants | GenericTerminalTransaction | GuildBankWithdrawal 
| GiveRewardBundle:None | GiveRewardBundle:Item |GiveRewardBundle:Achievement  
| GiveRewardBundle:Directive | GiveRewardBundle:Mission | GiveRewardBundle:CampaignChapter 
| GiveRewardBundle:Ding | GiveRewardBundle:ES_Season | SellBundle
| MailAddItem | RequestTrialItemLine | RedeemTerminalProxyItem
| PcZone::ReceiveEscrowPackage

## Example
```json
{
   "payload":{
      "character_id":"",
      "context":"SellBundle",
      "event_name":"ItemAdded",
      "item_count":"1",
      "item_id":"50110",
      "timestamp":"1606410737",
      "world_id":"13",
      "zone_id":"8"
   },
   "service":"event",
   "type":"serviceMessage"
}
```