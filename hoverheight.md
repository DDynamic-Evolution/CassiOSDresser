# Hoverheight

Use this plugin when shoes require a different standing height. Open **Plugins → Hoverheight → On**, then load the outfit so the app receives its height fields.

## Example with boots

Create these two folders inside the outfit.

```text
boots_1
base_0_0.100_0.005
```

Put the boots in the first folder and a base item that stays worn in the second. The `_0` keeps that item off the clothing menu. The remaining fields supply **Var 1** for the dressed state and **Var 2** for the undressed state, in metres. Here the offsets are 10 cm and 0.5 cm. With one height field both states use that value.

1. Choose **Clothing → boots → Undress** to apply Var 2. Choose **Dress** to return to Var 1.
2. If the height stays the same, check that `boots` occurs in `Lfeet` and is absent from `hhExclude` in [.conf](config.md). The supplied exclusions include `socks` and `stocking`.
3. Adjust **Var1 ++**, **Var1 --**, **Var2 ++** or **Var2 --** in 0.01 m steps. Save your chosen offsets in the folder name for future loads.

Use one height-bearing folder per outfit. Multiple folders can overwrite the values in scan order. Use decimal points. [OutfitCheck](plugins.md) flags values outside −2 to +2 metres.

The app temporarily uses 0.001 while seated on an object and 0.1 while sitting on the ground. On standing it resumes the selected offset. **Off** stops the timer and requests 0.001.

---

[Manual home](README.md) · [Troubleshooting](faq.md)
