This is how the `neocal` config file looks like:

```
[neocal]
default = personal
mode = agenda

[personal]
endpoint = <GAS URL>

[work]
endpoint = <GAS URL>
```

If you need to add a new calendar that will be used to fetch information, just create a new section, and add the `endpoint` key with the URL you got from the GAS setup.

When you call `neocal` without arguments and options, this will use the `default` calendar selected and the `mode` to render the data.

If you want to get information from other calendar just use the `-c <NAME>` or `--calendar <NAME>` option, like this:

```
neocal --calendar work
```

That will render your `work` calendar in the `agenda` mode; if you want to render your `work` calendar in the `calendar` mode, then simply execute:

```
neocal calendar --calendar work
```