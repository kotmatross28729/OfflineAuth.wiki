So, today we will look at how you can use the new skin format (full 2nd layer, 64x64) with OfflineAuth using [Customizable Player Models](https://modrinth.com/plugin/custom-player-models)

(I recommend learning [how to work with CPM first](https://github.com/tom5454/CustomPlayerModels/wiki))

## Main part

1) Download OfflineAuth [0.3.03+] and Customizable Player Models
2) Make sure useLegacyConversion is disabled: ![2025-04-19_16 31 39](https://github.com/user-attachments/assets/a51d169f-c01d-40e9-a398-05633934df9c)
3) Press G (default) to open the menu. Click "Models -> Open Skin Editor", and create a default model (either with slim arm format or normal) 
![2025-04-19_16 31 58](https://github.com/user-attachments/assets/5a06e8b6-a543-4d03-ae12-6d480980307b)
4) Click "Convert vanilla parts" and "Add 2nd Layer": 

![2025-04-19_16 33 06](https://github.com/user-attachments/assets/e23f0437-2697-4cdd-8c64-dd89cce13395)
![2025-04-19_16 33 27](https://github.com/user-attachments/assets/7896233c-11bb-475f-b113-b66fd349942e)


5) [Export as model](https://github.com/tom5454/CustomPlayerModels/wiki/Exporting)

6) Your skin should work: 

![2025-04-19_16 33 37](https://github.com/user-attachments/assets/43be3910-d3d7-452f-865c-707ab03748eb)

---

## Common problems

| Problem                                                                                                                                                             | Solution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1) The skin looks like this: ![2025-04-19_16 32 58](https://github.com/user-attachments/assets/ace3ebb0-e27f-4daf-8955-f63ec93c82f1)                                | Click "Convert vanilla parts" in model editor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 2) The skin looks like this (no 2nd layer): ![2025-04-19_16 33 21](https://github.com/user-attachments/assets/73e6b2c2-6890-4df1-a2f6-19b557f2aaff)                 | Click "Add 2nd Layer" in model editor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 3) The skin looks like this: ![2025-04-19_16 35 38](https://github.com/user-attachments/assets/583612a1-d2df-444d-979a-ac1fc7aadabb)                                | **[0.3.03]** In this case, your skin has the old 64x32 format, this can be solved [by converting it to the new (64x64) format](https://github.com/kotmatross28729/OfflineAuth/wiki/Guide:-New-skin-format-with-CPM#convert-64x32-to-64x64-or-64x64-to-64x32). **[0.3.04]** Since version 0.3.04, you no longer need to convert the old format to the new one for the main render. Make sure that `useLegacyConversion` is really disabled in the config, if not- disable it                                                                                                                                                                                                                                                 |
| 4) The skin looks like this (no transparency/translucency): ![2025-04-19_23 06 23](https://github.com/user-attachments/assets/23f6a814-d423-443d-845f-96b16c66d902) | If the skin does not have transparency/translucency (but it should), then its resolution doesn't match the `useLegacyConversion` setting (see ["Skins state table"](https://github.com/kotmatross28729/OfflineAuth/wiki/Guide:-New-skin-format-with-CPM#0304-skins-state-table), roughly speaking, when using the new format setting with the skin of the old, or when using the old format setting with the skin of the new, there will be no transparency/translucency) Transparency/translucency will be in the case when the setting for the new format and the skin of the new, or the setting of the old format and the skin of the old are used. So you will have to manually [convert it to the appropriate format](https://github.com/kotmatross28729/OfflineAuth/wiki/Guide:-New-skin-format-with-CPM#convert-64x32-to-64x64-or-64x64-to-64x32) |




### **[0.3.04]** Skins state table

`ULC = useLegacyConversion - true`

`!ULC+CPM = useLegacyConversion - false, + Customizable Player Models`

| Native skin resolution | !ULC+CPM / Main render | ULC / Main render | !ULC+CPM / Transparency/Translucency | ULC / Transparency/Translucency |
|------------------------|------------------------|-------------------|--------------------------------------|---------------------------------|
| 64x32                  | ✅                      | ✅                 | ❌                                    | ✅                               |
| 64x64                  | ✅                      | ✅                 | ✅                                    | ❌                               |
| 128x64                 | ✅                      | ✅                 | ❌                                    | ✅                               |
| 128x128                | ✅                      | ✅                 | ✅                                    | ❌                               |
| 256x128                | ✅                      | ✅                 | ❌                                    | ✅                               |
| 256x256                | ✅                      | ✅                 | ✅                                    | ❌                               |
| 512x256                | ✅                      | ✅                 | ❌                                    | ✅                               |
| 512x512                | ✅                      | ✅                 | ✅                                    | ❌                               |


---

## Convert 64x32 to 64x64 OR 64x64 to 64x32

1) Go to https://www.planetminecraft.com/skin-editor/
2) Upload your skin (`File -> Open file...`): ![1](https://github.com/user-attachments/assets/16a9fca5-1c8d-4ccb-b402-4b2a816e2bae)
3) Click `Edit -> Convert To Steve (full 64x64)` OR `Edit -> Convert To Steve (simple 64x32)`: 

![2](https://github.com/user-attachments/assets/719af70b-8517-45a0-b98d-093123547c4b)

4) Download the skin, apply it, should work: 

![2025-04-19_16 37 26](https://github.com/user-attachments/assets/99ec1a8d-2bb0-4eff-bd24-0e2ad473f8a7)





















