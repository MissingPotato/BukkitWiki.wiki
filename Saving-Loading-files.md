# Saving to files
The preffered format is YML, as we have a really good bukkit API that helps us use YML files. You can always make your own file format and name it whatever and save it however you want, but serialization is sooo much easier using YML, here's some examples.

```java
public boolean SaveToFile() {
    File folder = new File("plugins" + File.separator + "YOUR PLUGIN NAME" + File.separator );
    File EconomyDatabase = new File(folder + File.separator + "FILENAME.yml");
    YamlConfiguration yaml = new YamlConfiguration();

    // File and folder fix
    FixFolder(folder);


    // Save the bank accounts to file
    yaml.createSection("Accounts"); // This will create a section in your YML file
    // Sections are super cool because you can basically yml.load("section"); :)

    // saving to the section
    // please note the . after Accounts "Accounts.", we are adding the . because
    // that signals we are INSIDE the section ( look at the finished product to
    // see what we're talking about )
    yaml.set ("Accounts." + "first", "value");
    yaml.set ("Accounts." + "second", "second");

    // Actually save the thing
    try {
        yaml.save(EconomyDatabase);
    } catch (Exception ex ) {
        ex.printStackTrace();
    }

    return true;
}
```

The result should look something like this:
```yaml
Accounts:
    - first : 'value'
    - second: 'second'
```