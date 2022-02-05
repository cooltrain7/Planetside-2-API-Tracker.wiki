# ItemAdded
An event that is sent whenever a character unlocks and item. Context holds the source of the event, in the example this is a `SellBundle`

## Content

| Name | Type |
| --- | --- |
| character_id | string Long |
| event_name | string |
| item_count | string int |
| item_id | string int |
| timestamp | string long |
| world_id | string  int|
| zone_id | string int |

## Contexts
| | | | 
| --- | --- | --- |
| GiveRewardBundle:Ding | SkillGrantItemLine | GiveRewardBundle:Item  
| GenericTerminalTransaction | GuildBankWithdrawal | GiveRewardBundle:Mission  
| PcZone::ReceiveEscrowPackage | SkillGrantItem | SellBundle 
| GiveRewardBundle:None | ScriptAddItem | GiveRewardBundle:CampaignChapter 
| PcZone::ReceiveEscrowPackage | SkillGrantItem | SellBundle  
| GiveRewardBundle:None | ScriptAddItem | GiveRewardBundle:CampaignChapter 
| GiveRewardBundle:Achievement | GiveRewardBundle:Directive | RedeemTerminalProxyItem 
| RequestTrialItemLine | ReprocessAllSkillItemGrants |MailAddItem 
| GiveRewardBundle:ES_Season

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