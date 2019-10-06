**What you'll need:**

1. A Smart Phone with a GPS tracker such as [OwnTracks](https://www.home-assistant.io/components/owntracks/) or [Google Maps Location Sharing](https://www.home-assistant.io/components/google_maps/).
2. A Smart Thermostat such as a Nest or Ecobee, or a Thermostat that can receive commands from HA

---
It's never fun to come home to a hot and humid home just to have your AC kick on as soon as it detects you on your WiFi or however else you have your local presence set up. Like you, I used to also come home and be miserable until the HVAC finally caught up to my comfortable temperatures. Depending on your preferences this could take TENS OF MINUTES! That simply will not do.

Enter the [Proximity Component](https://www.home-assistant.io/components/proximity/).  

***This tutorial assumes you know the basics of YAML and making changes to your configurations. It is also assumed you already have a functioning GPS device tracker in your configuration.***

While this may seem pretty basic as far as automatons go, especially for the HA veterans, this could benefit a lot of newer users, or users that never knew the Proximity Component even existed. I also enjoy writing these. 

---

After you have your GPS Device Tracker setup on your phone and in HA, we have to make several changes to your *configuration.yaml* and you can mostly copy the example I have below:

    proximity:
      home:
        devices:
          - device_tracker.sean_pixel3
          - device_tracker.emily_pixel3
        tolerance: 100 #In meters
        unit_of_measurement: mi #Used for travel distances
    
    zone:
      - name: home
        latitude: !secret latitude
        longitude: !secret longitude
        radius: 200 #In meters
	
You should already have your Longitude and Latitude from your initial set up, but if for some reason you don't you can easily find that information here: https://www.latlong.net/

My wife and I personally use [OwnTracks](https://www.home-assistant.io/components/owntracks/) for our GPS Trackers which are seen under the devices section. The thing that gets confusing here is that this component uses different units of measurement in its settings. I added comments to make it a little easier. You may need to change values in these settings to be more accurate for your home.

Changing the Zone to a larger number simply increases the Radius of when HA will determine you are "Home." I recommend not making this number too large.

Go ahead and save your file and restart HA to confirm that you have a *proximity.home* in your entities.

Once confirmed, we now need to add some automatons! We own a Nest Thermostat which is capable of presence detection, but I always found it incredibly unreliable. I disabled all presence setting for Nest and use HA solely to control it. This also means that whenever the house becomes empty, an automation sets the Nest to Away and Eco mode. I'm going to include my automatons for Away Mode so the following automatons make sense.

     - alias: 'Away Mode'
        initial_state: 'on'
        trigger:
          platform: state
          entity_id: group.family
          to: 'not_home'
        action:
          - service: climate.set_operation_mode
            data:
              entity_id: climate.living_room
              operation_mode: 'eco'
          - service: climate.set_away_mode
            data:
              entity_id: climate.living_room
              away_mode: 'on'
		  
The actions in this automation sets our Nest to Eco Mode as well as the home satus to "Away". Pretty basic stuff.

---
Now here's the Proximity automation. The trigger here is important because as soon as HA detects our phones are within 15 miles of our home, the automation will fire and the home will start cooling down (or heating if it's winter). Feel free to adjust the proximity number to whatever your liking if you want it to fire sooner or later.

      - alias: 'Nest Proximity'
        initial_state: 'on'
        trigger:
          platform: numeric_state
          entity_id: proximity.home
          below: 15 #in miles
        condition:
          condition: and
          conditions:
            - condition: state
              entity_id: group.family
              state: 'not_home'
            - condition: template
              value_template: '{{ states.proximity.home.attributes.dir_of_travel == "towards" }}'
        action:
          - service: climate.set_operation_mode
            data_template:
              entity_id: climate.living_room
              operation_mode: >
                {% if states('sensor.season') == 'spring' or states('sensor.season') == 'summer' %}
                  cool
                {% elif states('sensor.season') == 'autumn' %}
                  auto
                {% else %}
                  heat
                {% endif %}
          - service: climate.set_away_mode
            data:
              entity_id: climate.living_room
              away_mode: 'off'
		  
**The Conditions:**

1. The first condition guarantees that the automation will only fire if everyone is away from the home.
2. The second condition ensures that HA will only fire if it determines that we are driving towards our home. It won't fire if we're driving to work or some other place, only if the system believes we are on our way home.

**The Actions:**

1. Our Nest supports several different Operation Modes: Cool, Heat, Auto, Eco, and Off. Depending on the current season, I have HA automatically change the Operation Mode to whatever is appropriate. In Spring and Summer it will change to Cool, Fall it will change to Auto, and Winter it will change to Heat. To use this setup you will also need to add the following to your *sensors.yaml*:

```
  - platform: season
    type: astronomical
```	
2. The second action simply turns off the Nest's Away Mode.

---
Once your automatons are entered, restart HA and you should be good to go! Now you will enjoy coming to a cooling home or an already cooled home and beat the heat!

[<img src="https://i.imgur.com/j7pTcmh.png">](https://www.buymeacoffee.com/gi2L3VGSo)