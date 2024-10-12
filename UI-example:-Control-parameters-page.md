The examples on other wiki pages include two use cases for `openhab-spot-price-optimizer`:
- [Optimizing the heating of domestic hot water to the cheapest hours](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Generic-Optimizer-‐-heating-domestic-hot-water-during-the-cheapest-hours-of-the-day)
- [Optimizing the heating of the house ](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Heating-period-optimizer)

The controlling of the boiler involved creating an Item `BoilerHours` which defines how many hours the water boiler needs to be ON.

While the HeatingPeriodOptimizer taking many aspects into account while optimizing the heating, it might be sometimes necessary to manually adjust the control points and force the heating ON or OFF for given times of the day.

This wiki page shows how to create an openHAB Page shown in the screenshot below which allows to modify the value of the `BoilerHours` Item and to force the a heating hour ON or OFF.

![image](https://github.com/user-attachments/assets/f030dba4-c32d-445e-8cfa-87d92702ef70)

# Create Items for forcing the heat pump compressor control points ON or OFF
Before we proceed to creating the actual openHAB Page, let's create two new Items for forcing the heat pump compressor ON or OFF at a given time.

Create two Items called `HeatPumpCompressorForceOn` and `HeatPumpCompressorForceOff` so that the type of these items is `DateTime`. You can also add category, semantic class and semantic property for these items as shown in the screenshot below.  

![image](https://github.com/user-attachments/assets/79e81658-9165-457b-a97a-025a1fc773b6)

# Create a new page
- Go to settings and create a new layout page
- Give a name to the page, for example _Control Parameters_ and make it visible in the sidebar
- The openHAB user interface for configuring the page content may feel a bit confusing in the beginning, but we want to create
-- A Block
-- Which will contain a Row
-- Which will contain a Column
-- And the Column will contain a Stepper Card which has the plus and minus buttons to adjust the value of the `BoilerHours` Item

For the date and time pickers for heat pump compressor, we want to create 
- A Block
- Which will contain a Row
- Which will contain a Column
- And the Column will contain a Input card for selecting a datetime on the local timezone to update `HeatPumpCompressorForceOn` and `HeatPumpCompressorForceOff` Items

![image](https://github.com/user-attachments/assets/78e0ec7a-94d5-45ce-86cd-cb524344bd99)

## Page configuration as code
If you wish, you can copy-paste the code of the whole page as a code instead of configuring it with the Design editor.

```yaml
config:
  label: Control Parameters
  sidebar: true
blocks:
  - component: oh-block
    config:
      title: Boiler & Domestic Hot Water
    slots:
      default:
        - component: oh-grid-row
          config: {}
          slots:
            default:
              - component: oh-grid-col
                config: {}
                slots:
                  default:
                    - component: oh-stepper-card
                      config:
                        item: BoilerHours
                        max: 24
                        min: 0
                        step: 0.25
                        title: Boiler hours
  - component: oh-block
    config:
      title: Heating
    slots:
      default:
        - component: oh-grid-row
          config: {}
          slots:
            default:
              - component: oh-grid-col
                config: {}
                slots:
                  default:
                    - component: oh-input-card
                      config:
                        type: datetime-local
                        inputmode: text
                        title: "Heat Pump Compressor: Force hour ON"
                        footer: =items.HeatPumpCompressorForceOn.state
                        name: HeatPumpCompressorForceOn
                        sendButton: true
                        clearButton: true
                        item: HeatPumpCompressorForceOn
  - component: oh-block
    config: {}
    slots:
      default:
        - component: oh-grid-row
          config: {}
          slots:
            default:
              - component: oh-grid-col
                config: {}
                slots:
                  default:
                    - component: oh-input-card
                      config:
                        type: datetime-local
                        inputmode: text
                        title: "Heat Pump Compressor: Force hour OFF"
                        footer: =items.HeatPumpCompressorForceOff.state
                        name: HeatPumpCompressorForceOff
                        sendButton: true
                        clearButton: true
                        item: HeatPumpCompressorForceOff
masonry: null
grid: []
canvas: []
```

# Trigger the Rules when the Items on the Control Parameters page are changed
The Control Parameters page is only an user interface for changing the values of the `BoilerHours`, `HeatPumpCompressorForceOn` and `HeatPumpCompressorForceOff` items. The Items don't do anything by themselves, you need to trigger a Rule when the values of these Items change.

# Run the BoilerOptimizer Rule when the BoilerHours item change
[Let's have a closer look at the example page for optimizing the boiler to the cheapest hours.](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Usage-example:-Generic-Optimizer-%E2%80%90-heating-domestic-hot-water-during-the-cheapest-hours-of-the-day#create-a-rule-boileroptimizer-to-calculate-the-control-points)

The Rule configuration looks like this 
![297786552-54faa316-2981-4112-b7bf-9f1a3a91e4d5](https://github.com/user-attachments/assets/51b293b4-4c54-41b9-8e71-21989300fcb7)

So we have already configured the Rule `BoilerOptimizer` to be run every time when the Item `BoilerHours` change. In other words, there is nothing more that we need to do, this Control Parameters page only provides a nice user interface with a Stepper Card to update the `BoilerHours` Item!
