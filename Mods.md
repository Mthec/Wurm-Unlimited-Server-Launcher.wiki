Mini-tutorial


WurmUIMod

This is the interface you need to implement to get something showing in the launcher.  [spoiler]To get started, here is a minimal example:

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

Firstly you need to implement WurmMod and WurmUIMod.  This requires two methods, one to pass a nicely formatted name that will be added to the list on the Server settings tab, and another that returns a Region to add to the UI.  Have a look at this link to see some of the options available to you.  Depending on exactly what you want to do VBox or GridPane are probably your best bets.  The first automatically stacks any items you pass to it, and the second allows you to place items in columns and rows.  Have a look at some JavaFX tutorials if you're stuck on deciding what to do.


Here is an expanded example of what you can do adding Configurable into the mix:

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

The name for getName can be created any way you wish, a simple string as in the first example, or using configure to get a stored value as in this one, or even generated based on some settings. configure passes the values stored in your mods mod.properties file and is called when the mod is first loaded so any values you can get there will be available before getRegion and getName called.[/spoiler]


WurmArgsMod

This is the interface that will allow you to get any arguments passed to the launcher.  You may have used "start=foldername" to start a server without bringing up the official UI.

[spoiler]

You also need to implement WurmMod when implementing WurmArgsMod.

import java.util.HashSet;
import java.util.Set;
import mod.wurmonline.serverlauncher.ServerController;
import org.gotti.wurmunlimited.modloader.interfaces.WurmArgsMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;

public class Example implements WurmMod, WurmArgsMod {

    public Set<String> getArgs() {
        Set<String> args = new HashSet<>();
        args.add("animals");
        return args;
    }

    public void parseArgs(ServerController controller) {
        String animals = controller.arguments.getOptionValue("animals");
        // Code that does something.
        System.out.println(animals + " animals created.");
    }
}

Which would result in:

>serverlauncher.bat animals=1000
1000 animals created.

You can specify as many arguments as you want.  parseArgs is optional, you only need it if you're not using WurmUIMod as well, or if you need the controller at all.  getArgs is called quite early on, but still after configure.  Here is an example that fetches the arguments from the mod.properties file using configure and uses them with WurmUIMod:

import javafx.scene.control.Label;
import javafx.scene.layout.Region;
import javafx.scene.layout.VBox;
import mod.wurmonline.serverlauncher.gui.ServerGuiController;
import org.gotti.wurmunlimited.modloader.interfaces.Configurable;
import org.gotti.wurmunlimited.modloader.interfaces.WurmArgsMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmUIMod;

import java.util.Arrays;
import java.util.HashSet;
import java.util.Properties;
import java.util.Set;

public class Example implements WurmMod, WurmUIMod, Configurable, WurmArgsMod {
    Set<String> args;
    String name;

    public String getName() {
        return name;
    }

    public Set<String> getArgs () { return args; }

    public void configure (Properties properties) {
        args = new HashSet<>(Arrays.asList(properties.getProperty("args").split(",")));
        name = properties.getProperty("name");
    }

    public Region getRegion(ServerGuiController controller) {
        VBox vbox = new VBox();
        for (String arg : args) {
            Label label = new Label(controller.arguments.getOptionValue(arg));
            vbox.getChildren().add(label);
        }
        return vbox;
    }
}

[/spoiler]


FXML

As well as creating the UI in code as the above examples, if you want something more complex, or just want to see it laid out before hand you can load an .fxml file instead.  Whilst you could write the file by hand, you can download Scene Builder to help you make layouts.

[spoiler]

An .fxml file looks something like this:

<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.scene.control.*?>
<?import javafx.scene.layout.VBox?>
<VBox prefHeight="400.0" prefWidth="600.0" xmlns="http://javafx.com/javafx/8.0.40" xmlns:fx="http://javafx.com/fxml/1" fx:controller="mod.wurmonline.MyController">
    <children>
        <TextField fx:id="nameText" promptText="Enter name" />
        <Button fx:id="saveButton" mnemonicParsing="false" onAction="#saveButtonClicked" text="Save" />
    </children>
</VBox>

If you use Scene Builder, make sure to set "controller" in the bottom left of the screen.  This is what connects your layout to your code.

package mod.wurmonline;

import javafx.scene.control.Label;
import javafx.scene.layout.Region;
import javafx.scene.layout.Pane;
import javafx.fxml.FXML;
import javafx.fxml.FXMLLoader;
import mod.wurmonline.serverlauncher.gui.ServerGuiController;
import org.gotti.wurmunlimited.modloader.interfaces.WurmMod;
import org.gotti.wurmunlimited.modloader.interfaces.WurmUIMod;

public class MyController implements WurmMod, WurmUIMod {
    ServerGuiController guiController;

    public Region getRegion(ServerGuiController guiController) {
        controller = guiController;

        try {
            FXMLLoader fx = new FXMLLoader(MyController.class.getResource("MyLayout.fxml"));
            fx.setClassLoader(this.getClass().getClassLoader());
            return (Region)fx.load();
        } catch (IOException ex) {
            logger.log(Level.SEVERE, ex.getMessage(), ex);
            Pane pane = new Pane();
            Label label = new Label("Players.fxml was not loaded.");
            pane.getChildren().add(label);
            return pane;
        }
    }
}

Because this layout is not the main window, you have to add a step in between what you'd normally do to load an .fxml.  So after creating a new FXMLLoader you need to setClassLoader to your classes classloader, otherwise it will try and find it on the launcher controller.  The catch section isn't necessarily needed, however if for some reason it does not find the .fxml file it will stop it bringing the whole launcher down.  Not that I had that happen to me...

    @FXML
    TextField nameText;
    @FXML
    Button saveButton;

    @FXML
    void saveButtonClicked() {
        saveButton.setDisable(true);
        String text = nameText.getText();
        // Save text somewhere.
    }

When you have your .fxml file loaded, you can access any of the items you set a name for by adding @FXML above them.  Same goes for methods, when the button is clicked it will call the onAction="" value.  Not all items have onAction, in which case you need to look into creating a ChangeListener.  Any items that allow the user to enter or alter information have getText or getValue or similar.  By keeping a reference to the button as well you can enable or disable it depending on how your mod works.

[/spoiler]


That should hopefully get you started.  Here are some examples I used for testing, you may find it useful to look at how they work, although they're what I based the above examples on.  If you want a look at something more complex have a look at the Players mod that's included with the launcher.  If you need any more information on JavaFX or FXML there are a good amount of tutorials and code snippets about.  I've only just started learning about them for this project, but if you want to ask any questions I shall try to answer them.