# Getting Started

## Open the demo

1. Clone the repository.
2. Open `eqssystem.sbproj` in S&Box.
3. Open `Assets/scenes/minimal.scene` and press Play.

The scene has an agent, a few walls and some tagged objects you can send the agent to: `steve`, `chest`, `crowbar` and `flower`.

![Demo scene](https://raw.githubusercontent.com/Maxime66410/EQS-System-S-Box/main/.github/assets/Screenshot01.jpg)

## The control panel

The top left corner shows the agent name, where it is going, its transform and the list of active tests.

The buttons on the left:

* **Send Custom Task** runs a query with the parameters typed in the Custom Task box
* **Random Path** runs a query with the default tests
* **Clear Cache** empties the list of past results
* **Stop All Tasks** stops the agent and removes every test
* **Stop Agent** stops the agent where it is

## Send a custom task

Type a parameter in the Custom Task box as `Key,Value` and press Enter. Then click **Send Custom Task**.

```
TargetObjectWithTag,crowbar
```

Every time you press Enter, the new text replaces the previous parameters. See [[Custom Parameters]] for the full list and the syntax.

## Settings

The gear button in the top right opens the settings window.

![Settings window](https://raw.githubusercontent.com/Maxime66410/EQS-System-S-Box/main/.github/assets/Screenshot03.jpg)

* **Debug Mode** shows the [[Debug Mode]] overlay
* **Geometry 2D** generates points in a circle instead of a sphere
* **Radius**, **Step**, **Desired Distance**, **Min Score Threshold** and **Stop Distance** match the component settings described in [[API Reference]]

Click **Push** to apply the values to the agent. **Reset** puts the demo values back: radius 380, step 33, desired distance 211, threshold 0.8 and stop distance 30.
