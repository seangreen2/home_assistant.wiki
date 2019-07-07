This is going to be a super basic tutorial on how to begin using Tasker to send commands to Home Assistant. This tutorial will turn off all your lighting whenever you plugin in your phone to charge at night before going to sleep. You should be able to take this example and also adapt it to other automations as needed.

**What You'll Need:**

* An Android Phone

* Smart Bulbs or Smart Switches

---
The first step you need to take is acquiring [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm&hl=en_US). I'm not sure what the alternative is for iOS users as I've only ever owned Android devices.

Before continuing with Tasker we need to ensure that you have a couple configuration settings set up. This automation requires you to use the now legacy api password. You can set this up by adding the following to your configuration.yaml:

    http:
      api_password: YOUR_PASSWORD_HERE

Next, we'll have to create a script which is basically an automation but with more bells and whistles. To begin you will need to add the following to enable scripts in your configuration.yaml:

    script:

Now we need to add the script itself. The thing to keep in mind here is that ***a script is not formatted like an automation and things will probably be out of place of what you're normally used to.*** I will paste what I have for my bedtime script below and will give an explanation for each of the conditions and actions. You will be able to customize this to your liking.

      bedtime:
        sequence:
          - condition: and
            conditions:
              - condition: state
                entity_id: group.sean
                state: 'home'
              - condition: time
                after: '20:00:00'
                before: '07:00:00'
              - condition: template
                value_template: "{{ not is_state('media_player.bedroom_tv', 'playing') }}" # NOT condition
              - condition: template
                value_template: "{{ not is_state('media_player.bedroom_tv', 'paused') }}" # NOT condition
              - condition: template
                value_template: "{{ not is_state('media_player.living_room_tv', 'playing') }}" # NOT condition
              - condition: template
                value_template: "{{ not is_state('media_player.plex_living_room_tv', 'paused') }}" # NOT  condition
              - condition: template
                value_template: "{{ not is_state('media_player.plex_living_room_tv', 'playing') }}" # NOT conditio
          - service: automation.turn_off
            entity_id: automation.bedroom_auto_brightness
          - service: light.turn_off
            data:
              entity_id: group.bedtime_lights
              transition: 2
          - service: switch.turn_off
            entity_id: switch.outside_lights
          - service: switch.turn_off
            entity_id: switch.office_fan
          - service: input_boolean.turn_on
            data:
              entity_id: input_boolean.bedtime_sean

**The Conditions:**

1. This script will only begin if I'm at home. Everyone has various methods of charging so I don't want this script firing if I start charging my phone in the car or somewhere else.

2. This script will only begin after 8:00pm and before 7:00 am. This is a generous window for the script to fire whenever my phone is plugged in to charge. These times can be adjusted to your lifestyle.

3. Conditions 3-7 ensure that the script does not fire if my phone needs to be charged while we're watching something on the TV. These can be removed if not needed. 

**The Actions (Or Services):**

1. This is an important one for us. We have a motion sensor in the bedroom so this action turns off the automation that triggers the lights upon detecting any motion. Remove if you don't have motion-based lighting.

2. This action will essentially turn off all the lights that I have grouped. You can make your own group for whatever lights you would like to turn off.

3. This action will turn off a smart plug that powers some fairy lights on our screened porch.

4. If my office fan is still on, this action will turn it off.

5. I have other automations dependant on whether or not we're asleep. This input boolean will trigger on or off depending on this script triggers. This can be removed.

***After you have this entered, be sure to restart HA or the new settings will not take effect.***

Now for Tasker! Please note that this is not a tutorial for using Tasker, but I will give you enough of the basics to get this automation working. Tasker is a beast in itself but also very rewarding so be sure to give it all the permissions it needs on your phone.

1. Open Tasker on your phone and tap the large + button.

2. In the new menu tap State.

3. Tap "Power" and then tap "Power" again in the new menu.

4. In this new window, ensure that "Any" is selected under the Source header. After select the <- arrow in the upper left corner.

5. You will be prompted to create a New Task +. Tap that option and name it Bedtime HA or something similar.

6. You will now be in a new window. Tap the large + button and in the "Filter" field type "http" and select HTTP Post.

7. This is where it may get a little confusing [so I have a picture to help.](https://i.imgur.com/2Ukw3mv.png) Ensure that everything on your end looks how it does in the image.

This is what you will want this window to look with the Server:Port field containing the following with your information in it:

`http://YOUR_IP_ADDRESS:8123/api/services/script/turn_on?api_password=YOUR_PASSWORD_HERE`

After you have entered all your information as per the image above, tap the <- arrow in the upper left corner and you task will be ready! Tap the the <- arrow one more time to be taken back to the Profile screen where you began and you should have your Profile ready to go. 

You can now test to see if everything works. If the conditions you specified in the script are met, HA should turn off all the lights you have specified upon plugging your phone in to charge! No more flicking switches or telling Google/Alexa to turn off the lights for you.

[<img src="https://i.imgur.com/j7pTcmh.png">](https://www.buymeacoffee.com/gi2L3VGSo)