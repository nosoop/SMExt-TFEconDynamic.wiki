This is a list of common ways to apply attributes.

Keep in mind the following:

- If a name isn't specified, attributes are created using the attribute class as its name.
- You may create entries using existing class names at specific attribute definition indices by using the compatibility shim that ships with Econ Dynamic.  You may need to do so if using a plugin that relies strictly on the definition index.
- Attribute plugin developers should avoid shipping configuration files or setting definition indices when registering attributes to minimize the possibility of conflicts.

## Custom Weapons X

[Custom Weapons X](https://github.com/nosoop/SM-TFCustomWeaponsX), usually shortened to CWX.

Use the `attributes_game` section in the weapon's entry:

```
"attributes_game"
{
    "nosoop.mult_dmg_real"          "0.5"
    "nosoop.mult_gravity_active"    "0.6"
}
```

`attributes_custom` is a section for attributes using the [Custom Attribute Framework](https://github.com/nosoop/SM-TFCustAttr).  While formatted similarly, it is a separate, older (but still usable) ecosystem.

## TF2Items

The [manager's configuration](https://github.com/nosoop/SMExt-TF2Items/blob/11784a8f6b738e80a77c030cf8435af3b552ea16/tf2items.weapons.example.txt#L11-L14) uses a semicolon-separated pair denoting the attribute definition index and value:

```
"12"
{
    "quality"        "5"
    "level"          "100"
    "admin-flags"    "a"

    "1"              "134 ; 2"
    "2"              "2 ; 100"
    "3"              "4 ; 10"
    "4"              "6 ; 0.25"
}
```

You will need to set up a configuration file allocating an attribute definition index to each custom attribute class you would like to use.
