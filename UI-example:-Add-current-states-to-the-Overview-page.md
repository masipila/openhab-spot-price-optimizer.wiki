The examples on other wiki pages include two use cases for `openhab-spot-price-optimizer`:
- [Optimizing the heating of domestic hot water to the cheapes hours](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-water-boiler-using-a-contactor-and-relay-via-openHAB-GPIO-Binding)
- [Optimizing the heating of the house to avoid morning and evening price peaks](https://github.com/masipila/openhab-spot-price-optimizer/wiki/Controlling-a-Nibe-F1226-ground-source-heat-pump-using-a-relay-via-openHAB-GPIO-Binding)

If you ever need to toggle the devices ON or OFF manually, it's convenient to have an user interface for that. This page shows how to add the toggle switches to the Overview page.

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/fe1e9d4f-d5b1-4ede-979b-d406ef9ca747)

# Edit the Overview page (or create a new page)
- The openHAB user interface for configuring the page content may feel a bit confusing at the beginning, but we want to create
-- A Block
-- Which will contain a Row
-- Which will contain a Column
-- And the Column will contain a Toggle Card which can be used to toggle the associated Item ON or OFF

![image](https://github.com/masipila/openhab-spot-price-optimizer/assets/20110757/a311629d-8f6e-4b9d-8918-5f338698c0a5)

## Page configuration as code
If you wish, you can copy-paste the code of the whole page as a code instead of configuring it with the Design editor.

```yaml
config:
  label: Overview
blocks:
  - component: oh-block
    config:
      title: Current states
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
                    - component: oh-toggle-card
                      config:
                        item: BoilerPower
                        title: Boiler
        - component: oh-grid-row
          config: {}
          slots:
            default:
              - component: oh-grid-col
                config: {}
                slots:
                  default:
                    - component: oh-toggle-card
                      config:
                        title: Heat Pump Compressor
                        item: HeatPumpCompressor
masonry: null
grid: null
canvas: null
```
