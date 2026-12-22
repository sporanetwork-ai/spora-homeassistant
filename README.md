# Spora for Home Assistant

> **By invitation for now.** Anyone can install this integration, but only invited
> Spora homes can link their Home Assistant today. If yours is not one of them,
> Spora says so when you link it. We will say here when it opens.

[Spora](https://sporanetwork.ai) helps a home understand its own energy and
comfort. This integration lets a Spora member's Home Assistant tell Spora about
the home.

## What it does

Spora receives the list of this home's sensors of the kinds it supports – with their names, Home Assistant ids, kinds and rooms – the devices they belong to and your Energy setup, so you can choose which ones it follows. The list is sent again after changes and when Spora asks for it. Readings, and up to 90 days of their history, are sent only for the sensors you choose. Spora only reads: it never controls anything.

In detail:

- **The kinds Spora supports:** temperature, humidity, power and energy sensors;
  doors, windows, motion and presence; lights and switches. Sensors of other kinds
  are not listed and their readings are never sent – except that your Energy setup
  names the sensors it uses (for example gas or water meters and prices).
- **The list:** for each sensor of those kinds – including ones hidden or turned
  off in Home Assistant, marked as such – its name, its Home Assistant id (for
  example `sensor.living_room_temperature`), kind, unit, room and the integration
  it comes from, plus details Home Assistant keeps about it: its category, whether
  it is a group or has long-term statistics, and the type of its integration and
  whether that integration is built into Home Assistant; for the devices those
  sensors belong to, their name, maker, model, room, Home Assistant id, integration
  and type; the names of all your rooms and floors (and the floors' levels); your
  Energy setup as configured in Home Assistant (which can include gas and water
  meters, energy prices and the meter ids your energy provider's integration
  uses); and Home Assistant's version, time zone and temperature unit.
- **When the list is sent:** when you link Spora, after a restart, about a minute
  after any change to Home Assistant's lists of entities, devices, rooms or floors,
  after a change to your Energy setup, and whenever Spora asks for it again.
- **For Hue, Sonos, Shelly and SmartThings devices** also the device's identifier
  from that brand (for some brands derived from the device's network address),
  used to spot a device Spora already follows through that brand.
- **Readings:** only for the sensors you choose in the Spora app – the value, its
  time, unit and room, bundled about once a minute (the first ones within five
  minutes of your choice), plus up to 90 days of their hourly history, once.
- **A check-in every five minutes** with the versions of Home Assistant and of
  the integration.
- **It never controls anything:** it does not switch a device, change a setting
  or call a service in your Home Assistant.

## Requirements

- Home Assistant 2026.11 or newer
- A Spora home, and an administrator account in Home Assistant

## Install

**Home Assistant OS – with the Spora installer (no GitHub account needed):**

[Add the Spora installer to my Home Assistant](https://my.home-assistant.io/redirect/supervisor_app/?app=78aa02bb_spora_installer&repository_url=https%3A%2F%2Fgithub.com%2Fsporanetwork-ai%2Fspora-homeassistant-apps)

Choose **Add**, then **Install** and **Start** on the installer's page, and
restart Home Assistant when it asks. Spora then appears under
**Settings → Devices & services** as *Discovered*.

**Any Home Assistant – from the Marketplace:**

[Open Spora in the Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=sporanetwork-ai&repository=spora-homeassistant&category=integration)

Download it, restart Home Assistant, then add **Spora** under
**Settings → Devices & services → Add integration**.

## Removing it

1. Delete Spora under **Settings → Devices & services**. That ends the link: Spora
   stops receiving anything from this Home Assistant.
2. Remove its files: installed from the Marketplace, remove it there. Installed
   with the Spora installer: **uninstall the installer app first** – it starts
   with Home Assistant and would put the files back – then delete the
   `custom_components/spora` folder (uninstalling the installer does not remove
   it) and restart.

## Questions and problems

Open an issue in this repository. Security problems: report them privately, as
[SECURITY.md](SECURITY.md) explains – not in an issue. **Do not post personal details** – names,
addresses, your Home Assistant's address, tokens or log lines that contain them.
Spora members can also write to Spora from the app.

## Licence

Apache License 2.0 – see [LICENSE](LICENSE).
