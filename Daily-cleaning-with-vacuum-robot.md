# Context and objectives

I have a Xiaomi Roborock S50 cleaning my big single storey house. My objective is to let the vacuum clean the maximum of rooms when we are not at home. But it's not so easy due to the configuration of the house and existing obstacles:
* Curtains (on the floor)
* Furniture blocking access
* Room doors closed
* Children stuff on the ground
* Big carpet with black patterns (yes the vacuum will avoid the black pattern due to fall avoidance logic. Not so smart)
* Small and lite carpets
* Door to access the underground opened

I've tried to launch a simple cleaning and let _Rocky _(yes my vacuum is called _Rocky_) clean the whole house, but it's not efficient and regularly the vacuum is trapped somewhere. So I need to put some automation to make it work as the family expect.

**The way I've designed it**:
* Clean the house every workday starting at 10h00. I currently don't use presence detection to trigger the automation.
* No automatic cleaning during holidays
* Define mandatory zones (done everyday) and optional zones to be cleaned on demand
* Mandatory zones should be safe for _Rocky_ if we forget to check for potential obstacles before leaving the house.
* If daily cleaning is interrupted by users, it should be resumed avoiding zones already cleaned.
* Need notification at the end of the routine for monitoring and to remind me to clean the dust bin.

# Hardware, integrations and entities
## Hardware
* Xiaomi Roborock S50
* Barrier
* Xiaomi Aqara door sensor

## Integrations
* workday
* variable
* telegram
* xiaomi
* input_boolean
* input_select
* and lot of scripts.

# Automation

# Bonus, Tips & Tricks
IFTTT