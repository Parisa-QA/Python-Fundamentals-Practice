# lab_proof.md

## Program path

`homeguard_system.ipynb`

Python script copy:

`homeguard_system.py`

## Run command

In VS Code Jupyter Notebook:

1. Open `homeguard_system.ipynb`
2. Select a Python kernel
3. Click **Run All**

For the `.py` version:

```bash
python homeguard_system.py
```

## Fixed case output

```text
=== HomeGuard Security System ===
Mode: AWAY

Time: 14:30:00
[READING] Living Room Motion: No activity
[READING] Front Door: CLOSED
[READING] Back Door: CLOSED
[READING] Kitchen Temperature: 68°F (Normal)
[READING] Bedroom Temperature: 70°F (Normal)
[READING] Bedroom Smoke: CLEAR
[LOG] [14:30:00] All readings processed. No alerts.

Time: 14:31:00
[READING] Living Room Motion: Motion detected
[READING] Front Door: OPENED
[READING] Back Door: CLOSED
[READING] Kitchen Temperature: 68°F (Normal)
[READING] Bedroom Temperature: 72°F (Normal)
[READING] Bedroom Smoke: CLEAR
[ALERT!] 🚨 HIGH: SECURITY: Living Room motion detected while in AWAY mode!
[LOG] [14:31:00] Sending notification to homeowner...
[ALERT!] 🚨 HIGH: SECURITY: Front Door opened while in AWAY mode!
[LOG] [14:31:00] Sending notification to homeowner...
[ALERT!] 🔥 CRITICAL: SECURITY: Multiple security sensors triggered at the same time. Possible break-in!
[LOG] [14:31:00] Sending notification to homeowner...

Time: 14:32:00
[READING] Living Room Motion: No activity
[READING] Front Door: CLOSED
[READING] Back Door: CLOSED
[READING] Kitchen Temperature: 32°F (Frozen pipe risk)
[READING] Bedroom Temperature: 72°F (Normal)
[READING] Bedroom Smoke: CLEAR
[ALERT!] 🔥 CRITICAL: SAFETY: Kitchen temperature is 32°F. Frozen pipe risk!
[LOG] [14:32:00] Sending notification to homeowner...

Time: 14:33:00
[READING] Living Room Motion: No activity
[READING] Front Door: CLOSED
[READING] Back Door: CLOSED
[READING] Kitchen Temperature: 99°F (Too hot)
[READING] Bedroom Temperature: 72°F (Normal)
[READING] Bedroom Smoke: SMOKE DETECTED
[ALERT!] 🔥 CRITICAL: SAFETY: Kitchen temperature is 99°F. Equipment failure or fire risk!
[LOG] [14:33:00] Sending notification to homeowner...
[ALERT!] 🔥 CRITICAL: SAFETY: Bedroom smoke detected!
[LOG] [14:33:00] Sending notification to homeowner...

=== Alert Log DataFrame ===
    time severity category     sensor_id                                                                  message
14:31:00     HIGH SECURITY living_motion                          Living Room motion detected while in AWAY mode!
14:31:00     HIGH SECURITY    front_door                                    Front Door opened while in AWAY mode!
14:31:00 CRITICAL SECURITY        system Multiple security sensors triggered at the same time. Possible break-in!
14:32:00 CRITICAL   SAFETY  kitchen_temp                           Kitchen temperature is 32°F. Frozen pipe risk!
14:33:00 CRITICAL   SAFETY  kitchen_temp             Kitchen temperature is 99°F. Equipment failure or fire risk!
14:33:00 CRITICAL   SAFETY bedroom_smoke                                                  Bedroom smoke detected!

=== Alert Summary by pandas ===
severity category  total_alerts
CRITICAL   SAFETY             3
CRITICAL SECURITY             1
    HIGH SECURITY             2

=== Edge Case Test: Door Left Open ===
Time: 15:00:00
[READING] Front Door: OPENED
Time: 15:01:00
[READING] Front Door: OPENED
Time: 15:02:00
[READING] Front Door: OPENED
Time: 15:03:00
[READING] Front Door: OPENED
Time: 15:04:00
[READING] Front Door: OPENED
Time: 15:05:00
[READING] Front Door: OPENED
[ALERT!] 🔔 LOW: COMFORT: Front Door has been open for more than 5 minutes.

=== Edge Case Alert DataFrame ===
    time severity category  sensor_id                                           message
15:05:00      LOW  COMFORT front_door Front Door has been open for more than 5 minutes.

```

## Short explanation

This program creates smart-home sensors using a simple `Sensor` class. Each sensor reads a value, checks it with `if/else` rules, creates alerts when needed, and saves the readings and alerts into pandas DataFrames.

The main rules are:
- Motion or door activity in `AWAY` mode creates a security alert.
- Temperatures below 35°F or above 95°F create safety alerts.
- Smoke detection creates a critical safety alert.
- More than one security alert at the same time creates a possible break-in alert.
- A door left open for more than 5 minutes creates a comfort alert.

## Edge case explained

The edge case I handled is a door left open for more than 5 minutes. This matters because a door can be opened normally for a short time, but if it stays open too long, it may waste energy or become a safety/security problem.
