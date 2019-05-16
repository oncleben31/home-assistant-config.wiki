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
My vacuum robot is a Xiaomi Roborock S50 with latest firmware and registered in the Xiaomi Home app on the European server. So all is standard here. I had to hack the robot due to the patterns of the living room carpet (see below)

![carpet with black patterns](https://res.ikeaddict.com/products/4/40227902/0146815_PE305810_S3-250x250.jpg)

The vacuum try to avoid the black zone considering them as void. No way to deactivate the cliff sensors in the software. I've seen 3D printable cover for the previous version of Xiaomi vacuum and the final solution is a white paper tape on the sensor.

The consequences are I can't use the cliff sensor to avoid my vacuum falling in the underground access stairs when someone let the door open. I will in a near future add a vacuum barrier or/and Xiaomi zigbee door sensor to secure  _Rocky_.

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