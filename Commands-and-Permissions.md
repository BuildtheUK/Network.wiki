## **General Commands**
- `/debugstick` - uknet.debugstick
- `/light` - uknet.light
- `/barrier` - uknet.barrier
- `/gamemode` - uknet.gamemode
- `/clear` - uknet.clear
- `/phead` - uknet.phead
- `/ptime` - uknet.ptime
- `/season` - uknet.season
- `/msg, /tell, /w` - works similarly to default but supports multiple servers
- `/pmute` - toggle a personal mute on a player, you will no longer see their messages
- `/punmute` - unmutes a player you had muted
- `/focus` (`/fm, /focusmode`) - toggles focus mode, incoming chat will be hidden and players are invisible

## **Plot System**
### **Plot Difficulty Suggested**
- All: uknet.plots.suggested.all
- Easy: uknet.plots.suggested.easy
- Normal: uknet.plots.suggested.normal
- Hard: uknet.plots.suggested.hard

### **Plot Claiming**
- All: uknet.plots.claim.all
- Easy: uknet.plots.claim.easy
- Normal: uknet.plots.claim.normal
- Hard: uknet.plots.claim.hard

## **Regions**
- Join Regions: uknet.regions.join

## **Navigation**
- `/server` - uknet.navigation.server
- `/tpll` - uknet.navigation.tpll
- `/spawn` - uknet.navigation.spawn  
&nbsp;
- `/navigation add` - uknet.navigation.request
- `/navigation remove <location>` - uknet.navigation.remove
- `/navigation update <location>` - uknet.navigation.update
- `/navigation suggested <location>` - uknet.navigation.suggested  
&nbsp;
- Multiple Homes: uknet.navigation.homes
- Request Navigation Location: uknet.navigation.request
- Bypass Teleport Toggle: uknet.navigation.teleport.bypass

## **Progress Map**
- `/progressmap` - All
&nbsp;
- Edit progress map - uknet.progressmap.edit

## **Building Companion**
- `/buildingcompanion` or `/bc` - uknet.companion
Command details are listed [here](https://github.com/BTEUK/Network/wiki/Building-Companion)

## **Staff**
### **Staff Menu**
- Open staff menu: uknet.staff
- Review location requests: uknet.navigation.review
- Review region requests: uknet.regions.request
- Review plots: uknet.plots.review  
&nbsp;
- Manage regions: uknet.regions.manage
- Set region to public: uknet.regions.manage.public
- Set region to open: uknet.regions.manage.open
- Set region to locked: uknet.regions.manage.lock
- Transfer owner of region: uknet.regions.manage.owner
- Kick members from region: uknet.regions.manage.kick

### **Moderation**
- `/ban` - uknet.ban
- `/mute` - uknet.mute
- `/kick` - uknet.kick

### **Promote/demote**
- `/promote` - uknet.staff.promote - adds a role to a player
- `/demote` - uknet.staff.demote - removes a role from a player

### **Plot System**
- `/plotsystem create plot` - uknet.plots.create.plot
- `/plotsystem create location` - uknet.plots.create.location
- `/plotsystem create zone` - uknet.plots.create.zone  
&nbsp;
- `/plotsystem delete plot` - uknet.plots.delete.plot
- `/plotsystem delete location` - uknet.plots.delete.location  
&nbsp;
- Use SelectionTool: uknet.plots.select  
&nbsp;
- `/plotsystem setalias` - uknet.plots.setalias
- `/plotsystem movemarker` - uknet.plots.movemarker

**Lobby**
- `/portals reload` - uknet.lobby.portals.reload

## **Command Details**
### **PTime**
The command `/ptime` allows you to set the time of day for yourself.
&nbsp;
The supported formats for time are:
- afternoon, day, midnight, morning, night, noon, sunrise, sunset, example: `/ptime noon`
- HH:mm format, example: `/ptime 15:30`
- HHPM or HHAM, example: `/ptime 12PM`
- Minecraft time, example: `/ptime 6000`, Minecraft time goes from 0 to 23999, 0 being 6:00 in real life.
