### WurmUIMod

#### Example
This is the interface you need to implement to get something showing in the launcher.  To get started, here is a minimal example:
```java
import javafx.scene.control.Label;
import javafx.scene.layout.Pane;
import javafx.scene.layout.Region;
import mod.wurmonline.serverlauncher.gui.ServerGuiController;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmUIMod;

public class Example implements WurmMod, WurmUIMod {

    public String getName() {
        return "This Is My New Mod";
    }

    public Region getRegion(ServerGuiController controller) {
        Pane pane = new Pane();
        Label label = new Label();
        label.setText("It worked?");
        pane.getChildren().add(label);
        return pane;
    }
}
```
Firstly you need to implement **WurmMod** and **WurmUIMod**.  This requires two methods, one to pass a nicely formatted name that will be added to the list on the Server settings tab, and another that returns a Region to add to the UI.  

[Have a look at this link to see some of the Region options available to you.](http://docs.oracle.com/javafx/2/layout/builtin_layouts.htm)

Depending on exactly what you want to do VBox or GridPane are probably your best bets.  The first automatically stacks any items you pass to it, and the second allows you to place items in numbered columns and rows.  Have a look at some JavaFX tutorials if you're stuck on deciding what to do.

#### Doing something with it
Here is an expanded example of what you can do adding `Configurable` into the mix:
```java
import javafx.scene.control.Label;
import javafx.scene.layout.VBox;
import javafx.scene.layout.Region;
import mod.wurmonline.serverlauncher.gui.ServerGuiController;
import org.gotti.wurmunlimited.modloader.interfaces.Configurable;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmUIMod;

import java.util.Properties;

public class Example implements WurmMod, WurmUIMod, Configurable {
    String modName;
    int growthRate;
    String maximumAge;

    public String getName() {
        return modName;
    }

    public Region getRegion(ServerGuiController controller) {
        VBox vbox = new VBox();
        Label label1 = new Label(String.format("The animals on this server are set to age to the next growth stage every %d day%s.", growthRate, growthRate == 1 ? "" : "s"));
        Label label2 = new Label("The maximum age any animal may attain is " + maximumAge + ".");
        pane.getChildren().addAll(label1, label2);
        return pane;
    }

    @Override
    public void configure(Properties properties) {
        name = properties.getProperty("name");
        growthRate = properties.getProperty("growth");
        maximumAge = properties.getProperty("maxage");
    }

    // Code that changes server settings.
}
```
The name for `getName` can be created any way you wish, a simple string as in the first example, or using configure to get a stored value as in this one, or even generated based on some settings. `configure` passes the values stored in your mods `mod.properties` file and is called when the mod is first loaded so any values you can get there will be available before `getRegion` and `getName` are called.
