This interface allows you to add and load values from shared use of the `server_settings.properties` file which specifies values on a per database basis.  This can be particularly useful for server admins who don't have access to a GUI, or who want to change between common groups of settings.

In short, `dumpsettings` will ask your mod to load settings for a specific database from wherever the values are stored, and `loadsettings` will provide your mod with these values (changed or unchanged) so you can put them where they belong.  

[[For more information about these options, see here.|Command-line-options#Other options]]

The database specified by the option will be loaded before this interface's methods are called, so you can access any options that are normally accessible whilst the server is not running.

### Usage
**WurmMod** must also be implemented along with **WurmLoadDumpMod**.
```java
import org.gotti.wurmunlimited.modloader.interfaces.WurmLoadDumpMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;

import java.util.Properties;

public class Example implements WurmMod, WurmLoadDumpMod {

    @Override
    public String getComment() {
        return "Example";
    }

    @Override
    public void loadSettings(Properties properties) {
        // properties.getProperty(propertyName);
        // Set the appropriate values.
    }

    @Override
    public Properties dumpSettings() {
        Properties properties = new Properties();
        // Fetch the values and add them to the properties file.
        // properties.setProperty(propertyName, value);
        return properties;
    }
}
```
`getComment` is optional, but recommended.  When `server_settings.properties` is created, it puts the provided comment as a dividing comment in the file, making it easier to find the values visually.

`dumpsettings` must return a `Properties` object.  How you provide these values is up to you, but in order to avoid conflicts the property name should start with `someidentifier.` followed by whatever value name you want.  Using the mod name is probably a good idea.

`loadsettings` takes a `Properties` object, which unlike the one you provide in `dumpsettings` will give you all of the values stored in the file.

### Example
Here is a quick example that changes whether the `localserver` will use Epic settings or not.
```java
import com.wurmonline.server.ServerEntry;
import com.wurmonline.server.Servers;
import org.gotti.wurmunlimited.modloader.interfaces.WurmLoadDumpMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;

import java.util.Properties;

public class Example implements WurmMod, WurmLoadDumpMod {
    String CATEGORY = "example.";

    @Override
    public String getComment() {
        return "Example";
    }

    @Override
    public void loadSettings(Properties properties) {
        ServerEntry current = Servers.localServer;
        String isEpic = properties.getProperty(CATEGORY + "epic");
        if (isEpic != null || isEpic.length() > 0) {
            current.EPIC = Boolean.valueOf(isEpic);   
        }
        else {
            System.out.println("Invalid value for " + CATEGORY + "epic");
        }
    }

    @Override
    public Properties dumpSettings() {
        Properties properties = new Properties();
        ServerEntry current = Servers.localServer;
        properties.setProperty(CATEGORY + "epic", Boolean.toString(current.EPIC));
        return properties;
    }
}
```